# Introduction
ELF spy is a library for linux for writing tests using [fakes and spies](http://xunitpatterns.com/Test%20Double.html) in C++. It relies on code being compiled as [position independent code](https://en.wikipedia.org/wiki/Position-independent_code) uses the [ELF](https://refspecs.linuxfoundation.org/elf/elf.pdf) information found in the executable and its shared libraries to replace function entries in the global offset table at runtime, so that these are redirected to other functions(fakes), and at the same time allowing to forward(spy) to the original function.
The code under test needs no changes and is unaware of the additional calls that are being made in between a caller and a callee. 

Example: Given the following functions living in a shared object library:
```C++
void f() {
  add(1, 2);
  add(3, 4);
}

int add(int a, int b) {
  std::cout << "add(" << a << ", " << b << ") -> " << a + b << std::endl;
  return a + b;
}
```
ELFspy can be used to provide data for some assertions about the executing of f(). In the following the number of times add() is invoked, which arguments were passed to it for each invocation and where it was called from is recorded by the spies set up before f() is invoked 
```C++
int main(int argc, char** argv) {
  // initialise
  spy::GOTEntry::initialise(argc, argv);
  // add some spies about things that happen in f()
  auto add_arg0 = spy::arg_thunk<0>(SPY(&add));
  auto add_arg1 = spy::arg_thunk<1>(SPY(&add));
  auto add_call = spy::call_thunk(SPY(&add));
  auto add_stack = spy:stack_thunk(SPY(&add));
  f(); // invoke f()
  // test assertions
  assert(add_call->count() == 2);
  assert(add_arg0->value(0) == 1);
  assert(add_arg1->value(0) == 2);
  assert(add_arg0->value(1) == 3);
  assert(add_arg1->value(1) == 4);
  assert(add_stack->value().contains(SPY(&f)));
  for (spy::StackFrame frame : add_stack->value()) {
    std::cout << frame.name() << std::endl;
  }
  return 0;
}
```