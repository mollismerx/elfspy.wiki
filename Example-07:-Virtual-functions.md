ELFspy seamlessly treats an address to a virtual function as if it was not virtual. When obtaining a hook to the function, there is no instance dictating polymorphic behaviour, and since the _SPY_ macro refers to one function only, then it is logical that it is the class that was named when the function address was taken.

```C++
class MyClass
{
public:
  virtual ~MyClass();
  void method(int n);
  virtual void virtual_method();
};

class MyDerivedClass : public MyClass
{
public:
  virtual void virtual_method();
};

void func(MyClass*)
{
  std::cout << "func()" << std::endl;
}

int main(int argc, char** argv)
{
  // initialise
  spy::initialise(argc, argv);
  auto method_spy = SPY(&MyClass::virtual_method);
  MyClass my_object;
  auto method_this = spy::arg<0>(method_spy);
  auto method_fake = spy::fake(method_spy, &func);
  my_object.virtual_method();
  assert(method_this->value() == &my_object);
  MyClass* my_derived_object = new MyDerivedClass;
  my_derived_object->virtual_method();
  assert(method_this->size() == 1); // no new value captured
  MyClass* my_heap_object = new MyClass;
  my_heap_object->virtual_method();
  assert(method_this->value(1) == my_heap_object);
  return 0;
}
```
Virtual methods and Multiple inheritance also works. Virtual inheritance is currently not supported.