## Release critical
* Test on 32-bit systems

## Python engine
* Map last line of a multi-line string to the first on assignments
* Handle single-line strings-only (e.g., 'This is a comment')
* Expand paths to avoid ../ stuff in the web view
* Handle backslashes
* Correct data accumulation?
* On exceptions, it seems the covered data is NULL:ed??
* Use a C python module and skip the FIFO stuff altogether...

## Ptrace engine
* Use kernel 3.1 PTRACE_SEIZE, PTRACE_INTERRUPT instead of attach?
* Implement ARM-support
* Make portable to FreeBSD, Mac OS X

## Kernel engine
* Make the implementation work
* Use register_module_notifier to catch when modules are loaded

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
* const char * -> const std::string &

## Misc
* Use uint64_t for addresses
* Make ptrace build optional
