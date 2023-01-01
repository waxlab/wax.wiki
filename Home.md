# Api

- [wax.arg - Argument parsing](wax-arg)
- [wax.csv - CSV handling](wax-csv)
- [wax.fs - Filesystem handling](wax-fs)
- [wax.html - HTML handling](wax-html)
- [wax.json - JSON handling.](wax-json)
- [wax.table - extension to Lua standard table package](wax-table)
- [wax.template - Simple Lua embedded strings](wax-template)
- [wax - Wax Lua package core functionalities](wax)


# C Tooling

There are also C utilities to develop Wax Lua modules that can be found with
the project source:

- `src/c8l/*.h` : Cool is a set of C header libraries to make easier the memory
handling and simplify the use of arrays and strings on the heap.

- `w8l.h` : Wool is a C header library to deal to common Lua C Api code. While
it adds a small complexity layer, the readability of C code is improved and
sometimes decreased the chance to code typos. Also, there are polyfills, code
to fill the gap between Lua versions and help to build a single Wax library
codebase to be build to multiple Lua versions.

The documentation for C headers are, by now, inside their respective files.
