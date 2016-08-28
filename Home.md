# Introduction
ELF spy is a library for linux for writing tests using [fakes and spies](http://xunitpatterns.com/Test%20Double.html) in C++. It relies on code being compiled as [position independent code](https://en.wikipedia.org/wiki/Position-independent_code) uses the [ELF](https://refspecs.linuxfoundation.org/elf/elf.pdf) information found in the executable and its shared libraries to replace function entries in the global offset table at runtime, so that these are redirected to other functions(fakes), and at the same time allowing to forward(spy) to the original function.
The code under test needs no changes and is unaware of the additional calls that are being made in between a caller and a callee. 

To see how ELFspy is used and works see this small [[example|Example]] 

