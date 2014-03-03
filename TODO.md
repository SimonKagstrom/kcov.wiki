## Release critical
* Make lib::data_area static...
* Test on 32-bit systems
* python: Looses track of FIFO magic in some cases

## Python engine
* Map last line of a multi-line string to the first on assignments
* Handle single-line strings-only (e.g., 'This is a comment')
* Correct handling of exceptions in report_trace
* Expand paths to avoid ../ stuff in the web view
* Handle backslashes
* Use a C python module and skip the FIFO stuff altogether...

## Ptrace engine
* Use kernel 3.1 PTRACE_SEIZE, PTRACE_INTERRUPT instead of attach?
* Implement ARM-support
* Make portable to FreeBSD, Mac OS X

## ELF parser
* Rewrite to use libbfd
* Show unreachable code somehow (e.g., to detect goto fail; goto fail; dead code-type of errors)

## Server mode
* Separate output dir and database dir for --report-only
* Make it possible to supply multiple binaries for --report-only
* Produce database files of addresses-to-instrument so that binaries without symbols can be used
* Add a shared library that can be LD_PRELOAD:ed for coverage

## Misc
* Use uint64_t for addresses
* Make ptrace build optional
* Make robot framework tests stable (probably need to remove output dir between runs)