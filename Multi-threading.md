Multi-threading the Rack engine
===============================

Let's break down the current implementation of multi-threading and see what it offers and why it is how it is.

## Use the little rocket ship to choose how many threads you want.

There's no other way to put this - this is terrible. A user should not have to do this. Limiting the number of threads might be a configuration setting but it should not be a requirement. It's a very technical implementation detail to expose to a user.

What are the alternatives and why were they not chosen?

#### Alternative 1: Start a thread per core and sleep until needed.

Sleeps kill the rack engine.

This is the general form when having a processor intensive workload. A queue of work is provided and multiple threads take jobs off the queue, sleeping until a job is available. The problem is that the job queue is only 1 sample deep, that means that all modules must have their step method called only once. The time it takes to sleep a thread and wake it again does not work at audio rates of over 44k times a second.

A sample rate of 44.1khz gives us a maximum budget of 22µs per sample (less if higher sample rates are used). A wake may take from 0.1-30µs depending on cache hits, core migration, etc. Early experiments went with this route and provided worse performance than a single threaded engine.

#### Alternative 2: Add threads based on how long it takes to process samples.

This solution suffers from a number of small issues and one large one.

First, what threshold do we use for starting a new thread? If a patch uses 80% capacity, we can start a new thread, we're now using 40% capacity. If the patch is finished and doesn't grow, we're wasting 60% of our capacity.

Second, how do we measure processor use? Modules do not take the same amount of time to process samples for every call. Many modules batch their work, even in small batches, this means most calls are very fast but some take significant time. Other modules take different amounts of processing depending on the signals going into them or otherwise vary depending on their internal state.

This behaviour means that the engine can't look at the time it takes to produce one sample and make a decision to start or stop a thread - we need to average processor use over time. This introduces the big problem:

The audio module expands to fill all the processor time. This means that as far as the engine is concerned, it takes on average at least 22µs to produce a sample at 44.1khz regardless of how many modules are in the patch. The engine doesn't know what the audio module is. We can't completely exclude the audio module from our results because: a) there is no identifier to signal which module is the audio module and b) the audio module does need significant processing time of its own.

#### Alternative 3: Add a thread when stuttering occurs

This is bad for a number of reasons: the main one being that the problem has already occurred before we correct it. We also don't know the reason for the stuttering, it might be other applications on our system are starving us of cpu, in which case adding a thread will make matters worse. If we've got a single badly behaving module, no amount of extra threads will help and again, will only make matters worse.

This also doesn't let us remove threads that aren't needed anymore. We could measure usage and drop threads below a certain threshold, but then we've got all the usage measure issues noted before - if we can do that we don't need to try this approach. We could periodically drop old threads until stuttering happens again, but now we're just sabotaging what was a working system.

#### Decision

Since I couldn't find any other solutions to this problem, I went with asking the user how many threads to use. They can make informed decisions based on their environment and the behaviour of rack. But this is far from ideal and it's worth working for a more sophisticated solution that doesn't require this.

A last decision is where to store this configuration? Should it be stored at all or reset to 1 on every rack load? Reset to 1 on every patch load? Stored as a system setting? Stored as a patch setting? In the end, I chose to store it as a system setting to avoid polluting patches in the wild with random information that isn't used by the mainstream version of rack.

## Distribute the workload

Now that we know how many threads we're working with, we need to distribute the workload.

The engine cycle works in 2 steps:

1. Have each module produce its next output values.
2. Shuffle the output values to the corresponding input values using wires.

We cannot perform step 2 until step 1 is completely finished, this gives us a processing barrier between 1&2. Step 2 is a very lightweight, predictable process that can be done in a single thread, at least for now. But, technically there is also a processing barrier between steps 2&1 as well. Each operation must be completed in its entirety, guaranteed, before proceeding to the next.

> Note this is only for that particular engine implementation. The barriers can be defined more precisely: A module step cannot be performed until all inbound and outbound wires have been stepped (inputs have been set and outputs taken). A wire step cannot be performed until the modules at both ends of the wire have been stepped (the output is ready and the previous input has been consumed). To get things going, wires have a 0 initial value and all module initial outputs are considered to have been taken. A module with no wires should have no effect on the patch, however it should be stepped in sync with the other modules, although the exact nature of the sync is ambiguous.

This gives us the following task: distribute the calls to each module->step() across all the available threads. Once all the step methods have returned, call all the wire->step() methods. Once they're all done, repeat.

I chose the following implementation for the worker threads:

State:

* running - flag whether a thread should be running at all, set to false to kill the thread safely.
* stepping - flag whether the thread is ok to run module steps. If false, we're stepping wires and should wait.
* moduleIndex - shared atomic, the index of the last module that was processed.
* completedProcessors - shared atomic, the number of processors that have completed their work.

```C++
while (running) {
  block_waiting_for_stepping_to_be_true(); // or running to be false, edge case.
  increment_module_index_to_get_next_module_to_process();
  while (our_next_module_to_process_exists()) {
    step_next_module():
    increment_module_index_to_get_next_module_to_process();
  }
  set_stepping_to_false();
  signal_thread_complete();
}
```

This implementation distributes the work using a single shared atomic value. This works because when multiple threads increment an atomic value, each thread receives a unique value & all values are given to the calling threads with no gaps. Only atomics offer this feature without requiring locks.

The work is synchronised using the `completedProcessors` atomic. Once that value hits the number of processing threads we have, we know all work is complete and we're safe to step the wires.

These threads need some orchestration, which is done by the main engine thread. This thread:

1. Sets the initial states so that the shared module index points before the first module and the number of completed processors is 0.
2. Sets each processing thread to "stepping".
3. Spin wait for the `completedProcessors` atomic to match the number of audio processors we have.

Since the main thread has nothing better to do than wait for the other processors to complete, we have a spare thread, so we might as well put it to use processing modules too. We don't need to start spinning looking for `completedProcessors` to complete until we've run the `moduleIndex` off the end of the array, so there's very little wasted work here.

This implementation is actually relatively efficient, despite the spin waits. This is because the main thread only waits as long as it takes the last module to process on each worker thread. Unless a module on a worker takes an extraordinary amount of time to process, the main thread should not spend very long waiting for other threads at all.
(narrators voice, there is one module that takes an extraordinary amount of time to process).

The wasted busy spins are all on the worker threads in a well defined location, not the main engine thread.

There is an advantage to this implementation: When there are no additional worker threads the performance and behaviour of the single threaded engine is unchanged from stock (save for some minimal bookkeeping). No spins are performed at all since all the busy loops terminate immediately.

## Weaknesses with this distribution method

The main weakness here is that the additional threads are busy waiting. This isn't a huge problem, as they should only be busy waiting while waiting for the other threads to finish their final modules and for the wires to step. But since there's always one module that takes an extraordinary amount of time to process, we end up busy waiting during the engine time sync.

There is also some contention over the atomic `moduleIndex`. Whilst it's lock free, an atomic isn't actually free. The whole CPU is actually locked during each atomic operation (I may be out of date on this). Whilst faster than a lock, this still has implications. When only light modules are used, a lot of the processing time goes into contention in the atomic rather than processing the light modules. However, we are still talking very high processing rates, so it isn't much of an issue.

An alternative would be to have each thread know which modules it should process ahead of time by assigning modules to threads. This way, there are no contention issues during the actual module processing and we have only the one call per thread to the `completedThreads` atomic.

This becomes an impossible problem to solve however, since we can't tell the relative weight of the modules we hold to see if they're balanced - any module at any time could decide to take a long time to process a sample, leaving the following modules in the thread unprocessed when the other threads are spinning uselessly. And there's always one module that takes a long time to process a sample.

In practice, the atomics contention probably isn't an issue. I have data to show it exists, but only with light modules and processing rates far above what is reasonable for a patch.









