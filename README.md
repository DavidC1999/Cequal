# C=
C= is a small interpreted programming language implemented in C from scratch: lexer, recursive descent parser, and interpreter, with cross-platform Make builds.

## Why C=
After the great success of the C programming language, it is time for a sequel: C=.

This purely interpreted programming language improves upon a few things that C didn't get quite right:

**Type safety**

One of C's great shortcomings is it is not type safe. On the contrary, C= guarantees absolute type safety. This is achieved by only having one type. Everything is an integer. Always. This means no more writing 'uint64_t' everywhere. Every variable is an integer, every function returns an integer, every pointer is an integer.

**Build system**

C's build systems are the wild west. Make, CMake, Ninja... C='s solution is simple: pure interpretation. Just write your code, and run the interpreter. (Do make sure your code fits in one file though...)

## Building
This software has been developed on Pop!_OS 22.04 LTS. The Windows build has also been (briefly) tested on WSL with Ubuntu 22.04 LTS.

gcc version: 11.2.0  
make version: 4.3  
ar version: 2.38  

Building might work on earlier or later versions of any software versions mentioned here or on other Debian-based systems. Maybe even other Linux distributions. These are just the versions I used.

### Building for Linux
```bash
$ make [release]
```

### Building for Windows
Install the mingw-w64 cross compiler suite if you haven't already. I used version 10-win32 20220113.
```bash
$ sudo apt install mingw-w64
```

Now run the windows build script
```bash
$ ./build_windows.sh [release]
```

## Running a program
```bash
$ ./interpreter examples/fibonacci.ceq
```
