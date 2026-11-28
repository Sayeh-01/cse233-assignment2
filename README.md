# CSE233 Assignment 2

## Description
this repo has the Lab 5 C examples showing fork(), the linker and the loader, plus a Makefile to build them.

## Project Structure
- `process_creation.c` → the fork example

- `file1.c` / `file2.c` → the linker example (two files become one program)

- `simple_program.c` → the loader example (used with ldd)

- `Makefile` → builds all programs

- `answers.txt` → explanations of the code, the linker and the loader

- `screenshots/` → pictures of compiling and running
## Installation
You need Ubuntu with gcc and make:

```bash
sudo apt install build-essential
```
## Usage
run make to build, run each program with ./name, run ldd simple_program to see the libraries, and run make clean to delete the built programs.

```bash
make

make clean

./process_creation

./output_program

./simple_program

ldd simple_program

```
## Authors
Youssef Islam ElSayeh

## License
 MIT

## Project Status
Finished
