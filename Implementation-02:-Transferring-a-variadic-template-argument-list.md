Transferring a variadic template argument list from one template class instance to a different variadic template.

To open up the SPY's Hook class to outside use, a way to do
```C++
template <typename... ArgTypes>
class Hook
{
public:
  using VariadicList = ArgTypes...; // not possible
}
```
had to be found if a different template class with a variadic argument list is to be instantiated with the same argument list as a given Hook instance.

The following does the trick
```C++
template <typename... ArgTypes>
class Hook
{
public:
  template <template <typename...> class Other>
  struct Export
  {
    using Type = Other<ArgTypes...>;
  }
}
```
Now another template class can use the inner Export to instantiate itself with the same variadic template argument list as Hook
```C++
template <typename... ArgTypes> class SomeTemplate;
using Instance = Hook<int, double, std::string>;
using SomeTemplateInstance = typename Instance::template Export<SomeTemplate>::Type;
assert(std::is_same<SomeTemplateInstance, SomeTemplate<int, double, std::string>>::value);
```
If the other template class has template arguments preceding it's variadic template argument list, then the inner Export class can be modified (to handle all such cases) and used as follows
```C++
template <template <typename...> class Other, typename... Extra>
struct Export
{
  using Type = Other<Extra..., ArgTypes...>;
};
template <typename A, typename B, typename C, typename... ArgTypes> class SomeTemplate;
using Instance = Hook<int, double, std::string>;
using SomeTemplateInstance = typename Instance::template Export<SomeTemplate, X, Y, Z>::Type;
assert(std::is_same<SomeTemplateInstance, SomeTemplate<X, Y, Z, int, double, std::string>>::value);
```
 
