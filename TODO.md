## Release critical
* Test on 32-bit systems
* Correct CRC calculation for python scripts
* Use uint64_t for addresses

## Ptrace
* Use kernel 3.1 PTRACE_SEIZE, PTRACE_INTERRUPT instead of attach?

## Architectures
* Implement ARM-support for ptrace

## Server mode
* Separate output dir and database dir for --report-only
* Make it possible to supply multiple binaries for --report-only
* Produce database files of addresses-to-instrument so that binaries without symbols can be used
* Add a shared library that can be LD_PRELOAD:ed for coverage