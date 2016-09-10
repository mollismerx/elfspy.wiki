Given the following functions declared in a header f.h
```C++
int f();
int add(int a, int b);
```
and defined in a source file f.cpp in a shared object library:
```C++
int f() {
  int rv = 0;
  rv += add(1, 2);
  rv += add(3, 4);
  return rv;
}

int add(int a, int b) {
  std::cout << "add(" << a << ", " << b << ") -> " << a + b << std::endl;
  return a + b;
}
```
ELFspy can be used to provide data for some assertions about the execution of code, in this case f(), without modifying (or even recompiling) the code at all. In the following test program, the number of times add() is invoked, which arguments were passed to it for each invocation and what it returns is recorded by the spies set up before f() is invoked 
```C++
#include "f.h"
int main(int argc, char** argv) {
  // initialise
  spy::initialise(argc, argv);
  // add some spies about things that happen in f()
  auto add_spy = SPY(&add);
  auto add_arg0 = spy::arg<0>(add_spy);   // capture first argument passed to add()
  auto add_arg1 = spy::arg<1>(add_spy);   // capture second argument passed to add()
  auto add_call = spy::call(add_spy);     // capture number of times add() is called
  auto add_result = spy::result(add_spy); // capture return value from add()
  int rv = f(); // invoke f()
  // test assertions
  assert(rv == 10);
  assert(add_call->count() == 2);    // verify add is called twice
  assert(add_arg0->value(0) == 1);   // verify first argument of first call
  assert(add_arg1->value(0) == 2);   // verify second argument of first call
  assert(add_arg0->value(1) == 3);   // verify first argument of second call
  assert(add_arg1->value(1) == 4);   // verify second argument of second call
  assert(add_result->value(0) == 3); // verify return value of first call
  assert(add_result->value(1) == 7); // verify return value of second call
  return 0;
}
```
Spying can be used when you want to assert if a function is called correctly, a certain number of times and verifying the result in a context.