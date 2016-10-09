This is currently under development. As templates generate instances, it is only a specific instance which can be spied upon in a compiled executable, as each instance will have separate entries in the global offset tables.

The example below demonstrates this, but at the moment more work is needed to be done. 
```C++
template <typename T>
class Generic
{
public:
  void method();
};

template <typename T>
void Generic<T>::method()
{
  std::cout << "Generic<T>::method" << std::endl;
}

int main(int argc, char** argv)
{
  spy::initialise(argc, argv);
  {
    auto template_spy = SPY(&Generic<int>::method);
    auto template_call = spy::call(template_spy);
    Generic<int> gi;
    gi.method();
    assert(template_call.count() == 1);
    Generic<double> gd;
    gd.method();
    assert(template_call.count() == 1);
  }
  return 0;
}
```