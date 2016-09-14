Spying is one side of the ELFspy library, faking is another. An original implementation can be replaced by another implementation altogether. This can be very useful for testing in isolation, severing a piece of code from a component that is not available, or shared and unreliable, during test.

Continuing with the functions defined in Example 1, the _sub_ function is added 
```C++
int sub(int a, int b)
{
  return a - b;
}

int f() {
  int rv = 0;
  rv += add(1, 2);
  rv += add(3, 4);
  return rv;
}

int add(int a, int b) {
  return a + b;
}
```
This example shows how _sub_ can be used to replace _add_ inside of _f_.
```C++
{
  auto add_spy = SPY(&add);
  auto add_fake = spy::fake(add_spy, &sub);
  int rv = f();
  assert(rv == -2);
}
int rv = f();
assert(rv == 10);
```
Each call to _add_ actually calls _sub_ instead in the first invocation of _f_ yielding 1 - 2 + 3 - 4 = -2. When the _add\_fake_ instance goes out of scope it's destructor restores the original function, so the second invocation of _f_ yields 1 + 2 + 3 + 4 = 10.

An alternative is to do the same with a lambda. Since lambdas have captures, this enables function specific state to be maintained in the closure between invocations of the function.
```C++
auto add_spy = SPY(&add);
auto multiply = [](int a, int b) { return a * b; };
auto add_fake = spy::fake(add_spy, multiply);
int rv = f();
assert(rv == 14);
```
It is important to maintain the identical function signatures when faking a function. A likely very long compiler error occurs when this is not the case.