# CSE233 Assignment 2 — Basic Forks and C Style Development

This repository contains the C programs from Lab 5 (Process Management) for the
CSE233 Operating Systems course, together with written answers, a Makefile that
builds every example, and screenshots of the project files.

The code is small on purpose: each example focuses on one idea, either process
creation with `fork()`, or how the linker and the loader fit together when a
program goes from source code to a running process.

## Repository Contents

| File | Description |
|------|-------------|
| `process_creation.c` | Exercise 1 — demonstrates process creation with `fork()`. |
| `file1.c`, `file2.c` | Exercise 5 — two translation units that the linker joins into one executable. |
| `simple_program.c` | Exercise 6 — minimal program used to inspect dynamic libraries with `ldd`. |
| `Makefile` | Builds every example and provides `run` and `clean` targets. |
| `Answers.txt` | Written answers: code explanations, linker and loader theory, and the shell exercises. |
| `screenshots/` | Captures of the Makefile, the answers, the README and the LICENSE. |
| `LICENSE` | MIT License. |

## Installation

These instructions assume a Linux machine (or WSL), because `fork()` and `ldd`
are POSIX tools.

### Prerequisites

* GCC (GNU Compiler Collection)
* GNU Make
* `ldd` (ships with glibc)

On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install gcc make binutils
```

### Build

Clone the repository and build all three executables with a single command:

```bash
git clone https://github.com/<your-username>/cse233-assignment2.git
cd cse233-assignment2
make
```

That produces `process_creation`, `output_program`, and `simple_program`.

## Usage

Run the programs one by one:

```bash
./process_creation
./output_program
./simple_program
```

Or build and run everything in order:

```bash
make run
```

To inspect the dynamic libraries used by the last example, run `ldd` on it:

```bash
ldd simple_program
```

Clean the build products when you are done:

```bash
make clean
```

## Visuals

The Makefile used to build every example:

![The Makefile](screenshots/01-makefile.png)

The written answers, starting with process creation using `fork()` and the
background, stop, pause and resume exercises:

![Answers, part 1](screenshots/02-answers-part1.png)

The answers continue with the linker and the loader, followed by the start of
the README:

![Answers, part 2](screenshots/03-answers-part2.png)

The README: project contents, requirements and the build steps:

![README, part 1](screenshots/04-readme-part1.png)

The README continues with the dynamic libraries and the process-management
exercises:

![README, part 2](screenshots/05-readme-part2.png)

The end of the README and the MIT LICENSE text:

![LICENSE](screenshots/06-license.png)

## Support

If a build fails with `gcc: command not found`, install the prerequisites shown
above. If `fork()` cannot be resolved, you are compiling on native Windows
instead of Linux or WSL.

## Roadmap

* 0.1 — initial release with the six Lab 5 exercises and written answers (current)

## Contributing

This repository is a graded course assignment, so changes are not being
accepted. If you notice a typo, open an issue and it will be fixed.

## Authors and acknowledgment

Ahmed Walid

The README layout follows the [makeareadme.com](https://www.makeareadme.com/)
template. The examples follow the CSE233 Lab 5 handout on process management,
and the Banana bread from the faculty café kept me company through the
late-night debugging sessions while this was being finished.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file
for details.

## Project status

Complete; this repository was submitted for grading and is kept public as a
reference for the Lab 5 exercises.