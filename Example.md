Given the following functions defined in a source file in a shared object library:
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
and their declarations in a "f.h" file, ELFspy can be used to provide data for some assertions about the execution of f(). In the following test program, the number of times add() is invoked, which arguments were passed to it for each invocation and where it was called from is recorded by the spies set up before f() is invoked 
```C++
#include "f.h"
int main(int argc, char** argv) {
  // initialise
  spy::GOTEntry::initialise(argc, argv);
  // add some spies about things that happen in f()
  auto add_spy = SPY(&add);
  auto add_arg0 = spy::arg_thunk<0>(add_spy);
  auto add_arg1 = spy::arg_thunk<1>(add_spy);
  auto add_call = spy::call_thunk(add_spy);
  auto add_stack = spy:stack_thunk(add_spy);
  f(); // invoke f()
  // test assertions
  assert(add_call->count() == 2);
  assert(add_arg0->value(0) == 1);
  assert(add_arg1->value(0) == 2);
  assert(add_arg0->value(1) == 3);
  assert(add_arg1->value(1) == 4);
  auto f_spy = SPY(&f);
  assert(add_stack->value().contains(f_spy);
  for (spy::StackFrame frame : add_stack->value()) {
    std::cout << frame.name() << std::endl;
  }
  return 0;
}
```