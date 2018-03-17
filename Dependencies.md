### Compilation flags
ELF spy has been tested using the following compilation flags
```
-g -fPIC -O0
```
ELFSpy relies on technical details that are affected by compilation flags. These flags have been found to affect(i.e. break) the current implementation, where no workaround has been developed yet.

```
-z now
```
Removes the ".rela.plt" section from the library.so file.

```
-rdynamic
```
Needs to be investigated, changes the disassembly in gdb which might effect calling through the global offset table (?)

### Tools, libraries and OS
These are the version numbers that ELF spy has been verified to work with. elfspy is particularly sensitive to glibc changes in ELF.

glibc 2.27

g++ 7.3.0 -std=c++14

make 4.1

Ubuntu 18.04 (nightly build)

### Portability
ELFspy is dependent on the [dl_iterate_phdr](https://www.gnu.org/software/gnulib/manual/html_node/dl_005fiterate_005fphdr.html) call in glibc supported on Linux, but not available on a number of platforms (yet).

No Windows implementation yet, though [this article](https://www.codeproject.com/Articles/1043089/HotPatching-VERY-Deep-Inside) seems to hold the keys to one.
