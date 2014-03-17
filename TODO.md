## Release critical
* Web page: Describe that it supports python code in the feature list
* Test on 32-bit systems

## Python engine
* Map last line of a multi-line string to the first on assignments
* Handle single-line strings-only (e.g., 'This is a comment')
* Handle backslashes
* On exceptions, it seems the covered data is NULL:ed??
* Use a C python module and skip the FIFO stuff altogether...
* Disregard lines with only "},", "}" (as in map endings)
* Use select() to avoid hanging on input from the pipe (allows output generation while waiting)
* Accumulation of data is sometimes broken, unclear why

## Ptrace engine
* Use kernel 3.1 PTRACE_SEIZE, PTRACE_INTERRUPT instead of attach?
* Implement ARM-support
* Make portable to FreeBSD, Mac OS X

## Kernel engine
* Build the kernel itself and test
* Test with larger modules
* See if something can be done about .init.text, .exit.text
* Use select() to avoid hanging on input from the kernel (allows output generation while waiting)

## ELF parser
* Rewrite to use libbfd
* Show unreachable code somehow (e.g., to detect goto fail; goto fail; dead code-type of errors)

## Server mode
* Separate output dir and database dir for --report-only
* Make it possible to supply multiple binaries for --report-only
* Produce database files of addresses-to-instrument so that binaries without symbols can be used
* Add a shared library that can be LD_PRELOAD:ed for coverage

## C++11-izing, refactoring
* panic_if -> static_assert

## Misc
* Use uint64_t for addresses
* Make ptrace build optional
