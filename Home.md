#### Introduction
Code is data.

ELFspy is a library for linux for writing tests using [fakes and spies](http://xunitpatterns.com/Test%20Double.html) in C++. Fakes and spies work with an existing code base and allow functionality to be tested in isolation by replacing external dependencies, and by enabling assertions of the inner workings of functions without having change them. 

Mocks offer a way to unit test classes by inheriting from them and overriding their virtual functions. It is not possible to use a mocked version of a class in a test context where the instantiation is not done using a class factory, or the class instance is on the stack, or the method that is to be mocked isn't virtual. In addition, mocking by inheritance cannot be used for static member functions or ordinary functions.
Fakes overcome all these limitations by replacing the existing implementation with another one. Additionally the original implementation can be invoked, if done so explicitly.

With fakes it is possible to simulate errors that happen from operating system calls, by replacing the system call with an alternative one. With spies the original functions are called, but a spy "knows about" when, how and with which arguments it was called.
  
ELFspy relies on code being compiled as [position independent code](https://en.wikipedia.org/wiki/Position-independent_code) and uses the [ELF](https://refspecs.linuxfoundation.org/elf/elf.pdf) information found in the executable and its shared libraries to replace function entries in the global offset table at runtime, so that these are redirected to other functions(fakes), and at the same time allowing to forward(spy) to the original function.

The code under test needs no changes and is unaware of the additional calls that are being made in between a caller and a callee. 

To see how ELFspy can be used start by reading this [[example|Example 01: Spying on code]] 

ELFspy is under development, and information for the implementation is being pieced together from various references from the net. This still is a bit of a journey of learning. If you know anything of relevance to make ELFspy better aligned to ELF standard, glibc implementation, more portable or otherwise see something that should be better, your contribution is welcome.

Code is data.