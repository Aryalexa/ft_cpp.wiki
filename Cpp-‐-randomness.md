
## randomness
- `rand()` - Generates a pseudo-random number between 0 and RAND_MAX (default 32767, generally). `rand()` is deterministic and behaves based on its internal state.
- `rand() % N` - Limits random values to 0 to N-1.

🔅 Using only `rand()` will always get the same sequence of numbers every time the program runs.

- `srand(seed)` sets the seed to control the sequence of random numbers.
  - `rand()` produces a deterministic sequence from the same seed.
  - `srand(time(0))` is usually used, so it depends on the second the instruction is executed.

🔅 The state of rand() progresses independently of the time, but how quickly the program executes between rand() calls can affect which part of the sequence you're on.
- Now, if you repeatedly call rand() with very little time between calls (like in a tight loop), the internal state may not change enough to produce new, diverse values. You essentially stay within the same "area" of the sequence, meaning you might keep getting the same values or predictable patterns.
- By introducing sleep(1) between calls, you're slowing down the execution, which means:
  - The internal state of rand() has more time to evolve.
  - By the time you call rand() again, you're further along in the sequence and likely getting a new value.
- The internal state is updated with each call to rand(), but if the calls are too close together, you're more likely to see patterns due to insufficient state progression. Delays simply give the state more time to evolve and produce different results.
