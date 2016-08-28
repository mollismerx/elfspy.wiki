# Introduction
ELF spy is a library for writing tests using [fakes and spies](http://xunitpatterns.com/Test%20Double.html) in C++. It uses the [ELF](https://refspecs.linuxfoundation.org/elf/elf.pdf) information found in the executable and its shared libraries to replace function entries in the global offset table at runtime, so that these are redirected to other functions (fakes), but at the same time allowing to forward(spy) to the original function.

Example: Given the following functions living in a shared object library:
```C++
void f() {
  add(1, 2);
  add(3, 4);
  sub(2, 1);
  hello("John");
  hello("Mary");
}

int add(int a, int b) {
  std::cout << "add(" << a << ", " << b << ") -> " << a + b << std::endl;
  return a + b;
}

int sub(int a, int b) {
  std::cout << "sub(" << a << ", " << b << ") -> " << a - b << std::endl;
  return a - b;
}

void hello(const char* person) {
  std::cout << "Hello " << person << std::endl;
}
```
ELFspy can be used to provide data for some assertions about the executing of f().
```C++
int main(int argc, char** argv)
{
  // initialise
  spy::GOTEntry::initialise(argc, argv);
  // add some spies about things that happen in f()
  // auto f_call = spy::call_thunk(SPY(&f)); // nicer
  // auto f_call = spy::make_call_thunk(SPY(&f));
  auto add_arg0 = spy::make_arg_thunk<0>(SPY(&add));
  auto add_arg1 = spy::make_arg_thunk<1>(SPY(&add));
  auto add_call = spy::make_call_thunk(SPY(&add));
  auto add_stack = spy::make_stack_thunk(SPY(&add));
  f();
  // assert(f_call->count() == 1);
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