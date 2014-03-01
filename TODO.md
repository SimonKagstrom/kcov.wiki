## Release critical
* Test on 32-bit systems
* Handle ctrl-c for Python scripts (leaves processes!)

## Python engine
* Improve handling of multi-line strings
* Map last line of a multi-line string to the first on assignments
* Handle backslashes

## Ptrace engine
* Use kernel 3.1 PTRACE_SEIZE, PTRACE_INTERRUPT instead of attach?

## ELF parser
* Rewrite to use libbfd
* Show unreachable code somehow (e.g., to detect goto fail; goto fail; dead code-type of errors)

## Architectures
* Implement ARM-support for ptrace

## Server mode
* Separate output dir and database dir for --report-only
* Make it possible to supply multiple binaries for --report-only
* Produce database files of addresses-to-instrument so that binaries without symbols can be used
* Add a shared library that can be LD_PRELOAD:ed for coverage

## Misc
* Use uint64_t for addresses
* Make ptrace build optional
