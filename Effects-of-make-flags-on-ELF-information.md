ELFSpy relies on technical details that are affected by compilation flags. This page lists the ones that affect the current implementation, where no workaround has been developed yet.

-z now

Removes the ".rela.plt" section from the library.so file.

-rdynamic

Needs to be investigated, changes the disassembly in gdb which might effect calling through the global offset table (?)

