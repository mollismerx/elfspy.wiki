Non-static class member functions all require the presence of an instance to execute upon. By convention this is equivalent to calling a function passing the this pointer as the first argument. This is important to realise when spying on or faking a function.

Given a class definition in MyClass.h
```C++
class MyClass
{
public:
  void method(int n);
};
```
The following example can be used
```C++
#define class struct
#define private public
#define protected public
#include "MyClass.h"

int main(int argc, char** argv) {
  spy::initialise(argc, argv);
  // add some spies about things that happen in f()
  auto method_spy = SPY(&MyClass::method);
  auto method_arg0 = spy::arg<0>(add_spy);   // capture the this pointer passed to method
  auto method_arg1 = spy::arg<1>(add_spy);   // capture the int argument passed to method
  auto method_fake = spy::patch(method_spy, [](MyClass*, int n) { std::cout << "fake" << n << std::endl; };
  MyClass my_object;
  my_object.method(117);
  assert(arg0->value() == &my_object);
  assert(arg1->value() == 117);
  return 0;
}
```
As Martin Fowler wrote [["friends touch each others private parts"|http://martinfowler.com/bliki/AccessModifier.html]], but the first three lines do not even wait to be given permission. Class unit tests should be granted friend priveleges, as they are intimately connected to the logic anyhow, and usually maintained together - although in separate files - with the class. The #defines achieve this without having to impose anything on the class.