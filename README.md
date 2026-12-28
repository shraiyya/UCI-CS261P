# Data structures and algorithms coursework

Python implementations of cuckoo hashing, Fibonacci heaps, zip trees, skip lists, and tries.

## Project scope

Five supplied test scripts completed successfully during the audit. Some scripts print expected values rather than asserting them, so exit status alone is not complete correctness evidence.

## Repository guide

- [Extra Credit Project](Extra%20Credit%20Project)
- [Project 1](Project%201)
- [Project 2](Project%202)
- [Project 3](Project%203)

## Technical design

Each project separates data structures from supplied tests. Project-local requirements.py files expose the implementations to the test scripts.

## Technology

Python standard library.

## Setup and usage

Run each test script from its project directory so its local requirements.py imports resolve. That filename contains module imports, not pip dependencies.

```sh
(cd "Project 1" && python3 project1_tests.py && python3 project1_tests_24.py)
(cd "Project 2" && python3 project2_tests.py)
(cd "Project 3" && python3 project3_tests.py)
(cd "Extra Credit Project" && python3 project_ec_tests.py)
```

## Results and limitations

Five supplied test scripts completed successfully during the audit. Some scripts print expected values rather than asserting them, so exit status alone is not complete correctness evidence.

## Next improvements

- Add assertion-based edge cases and deterministic seeds for randomized structures.
- Keep historical results distinct from newly measured outcomes.

## Attribution and reuse

This repository preserves historical coursework or project material. Third-party datasets, course material, and libraries retain their original terms. No new project-wide license is asserted.
