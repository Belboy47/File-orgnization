# C++ File Organizer

A command-line filesystem learning project that groups files by extension and copies them into corresponding folders, adding numbered suffixes when a destination filename is already taken.

## Concepts explored

- C++17 `std::filesystem` directory iteration and path construction
- Associative containers for grouping filenames
- File copying and collision handling
- Console input

## Build and run

Compile `main.cpp` using a C++17-capable compiler. For example, with GCC:

```sh
g++ -std=c++17 main.cpp -o organizer
```

**Use a disposable test directory first.** Run the executable with the working directory set to the directory you intend to organize, and enter that directory when prompted.

## Known limitations

- This version creates extension folders relative to the working directory but constructs copy destinations relative to the supplied path. Those locations must match for the intended behavior.
- It does not robustly distinguish regular files from other directory entries or handle filesystem exceptions.
- It is non-recursive and copies rather than moves files. Files without extensions are skipped.

## Status

Original learning implementation retained. Not intended for unattended operation or use on important files. The repository contains older executable and editor artifacts; compiling from source is preferable. No fresh build or runtime test was performed during this documentation review.
