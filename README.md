<div align="center">
  <img src="./assets/readme-c-notes.svg" alt="C-NOTES animated 3D banner" width="100%">
</div>

A collection of C programming course material: theory notes, practice
questions, practical laboratory programs, and the matching unit PDFs.

## Repository contents

| Directory or file | Contents |
| --- | --- |
| [`ALL THEORY`](./ALL%20THEORY/) | Six Markdown units covering C programming fundamentals through file handling. |
| [`ALL QUESTIONS`](./ALL%20QUESTIONS/) | 50 standalone C programs organized from basic output and operators through loops, bitwise operations, and menus. |
| [`ALL PRACTICALS`](./ALL%20PRACTICALS/) | 14 laboratory practical programs covering IDE setup, control flow, functions, recursion, arrays, matrices, strings, pointers, structures, unions, and files. |
| `UNIT 1.pdf` - `UNIT 6.pdf` | PDF notes corresponding to the six course units. |

## Reading and using the material

- Start with [`ALL THEORY/README.md`](./ALL%20THEORY/README.md) for the
  unit-by-unit outline.
- Use [`ALL QUESTIONS/README.md`](./ALL%20QUESTIONS/README.md) to find a
  small program for a particular C topic.
- Use [`ALL PRACTICALS/README.md`](./ALL%20PRACTICALS/README.md) for the
  consolidated practical exercises and setup instructions.
- The PDF files in the repository root are the original unit documents.

## Running a C program

Each question and practical is a separate source file with its own `main`
function. Compile and run one file at a time. For example:

```bash
cc -std=c99 -Wall -Wextra -pedantic "ALL QUESTIONS/01_hello_world.c" -o hello
./hello
```

On Windows, the executable may be named `hello.exe`.
