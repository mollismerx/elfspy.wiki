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
