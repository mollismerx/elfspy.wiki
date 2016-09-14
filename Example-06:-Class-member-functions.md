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

void func(MyClass*, int n)
{
  std::cout << "func(" << n << ")" << std::endl;
}

int main(int argc, char** argv)
{
  // initialise
  spy::initialise(argc, argv);
  auto method_spy = SPY(&MyClass::method);
  MyClass my_object;
  {
    auto method_this = spy::arg<0>(method_spy);
    auto method_arg0 = spy::arg<1>(method_spy);
    auto method_fake = spy::fake(method_spy, &func);
#if 0
      [](MyClass* object, int n)
      {
        std::cout << "fake(" << n << ")" << std::endl;
      });
#endif
    my_object.method(117);
    assert(method_this->value() == &my_object);
    assert(method_arg0->value() == 117);
  }
  my_object.method(314);
  {
    auto method_this = spy::arg<0>(method_spy);
    auto method_arg0 = spy::arg<1>(method_spy);
    auto lambda = 
      [](MyClass* object, int n)
      {
        std::cout << "fake(" << n << ")" << std::endl;
      };
    auto method_fake = spy::fake(method_spy, lambda);
    my_object.method(256);
    assert(method_this->value() == &my_object);
    assert(method_arg0->value() == 256);
  }
  return 0;
}
```
As Martin Fowler wrote [["friends touch each others private parts"|http://martinfowler.com/bliki/AccessModifier.html]], but the first three lines do not even wait to be given permission. Class unit tests should be granted friend priveleges, as they are intimately connected to the logic anyhow, and usually maintained together - although in separate files - with the class. The #defines achieve this without having to impose anything on the class.