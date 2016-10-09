The SPY macro is part of the core that makes ELFspy work. It replaces the entry of a function in the global offset table with an entry to its own function that "does some work" before forwarding to the original replaced entry or it can be instructed to forward to a completely different function (a fake) which only simulates the original.
The SPY macro takes an address of a function returns an instance that acts as a Hook for each function passed to it. This instance controls the replacing of the original global offset table entry and the restoring of it, and allows spies to be added before the function is invoked by a caller.
To provide a separate instance for each function the SPY passes the function address as a template parameter thus generating a unique type for the function. Static data members of this type are used to maintain information on how it is being tested.
When using a function address as a template parameter it is necessary that the template define the argument types before the function pointer is used. This can be very verbose and not generic to the number of arguments or types as shown.
```C++
template <typename R, typename A, R (*FUNC)(A)> class Function;
```
the SPY macro side steps all this verbosity and very simply only requires the address of the function, no matter its signature. This is accomplished using some overloading, variadic template arguments and nested templates in templates. The following attempts to disentable this. First the definition of the SPY macro.
```C++
#define SPY(F) decltype(spy::impl::create(F))::Instance<F>(#F)
```
The F argument is used three times. First it is passed to an overloaded function create from which the return type of the expression is captured with decltype. This is the type of the outer template. The Instance template nested in the outer template again takes F as a template class argument. Since its outer parent template class has captured the return type and argument types of the function signature, the inner Instance template can make use of this. Finally F is converted to a const char* to capture its name and help with diagnostics. Using a class method as example this is shown here.

Function is an outer template class returned from the overloaded version of create() that accepts function pointers
```C++
namespace spy { namespace impl {
template <typename R, typename... Args>
struct Function {
  // use CRTP as Hook uses static members
  template <R (*FUNC)(Args...)>
  struct Instance : public Hook<Instance<FUNC>, R, Args...> {
    Instance() : Hook<Instance<FUNC>, R, Args...>(FUNC) { }
  };
};
```
Method is an outer template class returned from the overloaded version of create() that accepts member function pointers
```C++
namespace spy { namespace impl {
template <typename R, typename T, typename... Args>
struct Method {
  template <R (T::*METHOD)(Args...)>
  struct Instance : public Hook<Instance<METHOD>, R, T, Args...> {
    Instance() : Hook<Instance<METHOD>, R, T, Args...>(METHOD) { }
  };
};
```
The overloaded create method returns a different type for each function signature type
```C++
namespace spy { namespace impl {
template <typename R, typename... Args>
auto create(R (*)(Args...)) -> Function<R, Args...>;
template <typename R, typename T, typename... Args>
auto create(R (T::*)(Args...)) -> Method<R, T, Args...>;
template <typename R, typename T, typename... Args>
auto create(R (T::*)(Args...) const) -> ConstMethod<R, T, Args...>;
template <typename R, typename T, typename... Args>
auto create(R (T::*)(Args...) volatile) -> VolatileMethod<R, T, Args...>;
template <typename R, typename T, typename... Args>
auto create(R (T::*)(Args...) const volatile) -> ConstVolatileMethod<R, T, Args...>;
```
An example class
```C++
class MyClass {
public:
  void method();
};
```
The spy macro definition again and its use.
```C++
#define SPY(F) decltype(spy::impl::create(F))::Instance<F>(#F)
SPY(&MyClass::method);
```
Here F will be accepted by the second create() overload and decltype will capture Method<void, MyClass>. The resulting code from SPY will then be 
```C++
spy::impl::Method<void, MyClass>::Instance<&MyClass::method>("&MyClass::method")
```
All instances created with the SPY macro derive from the spy::Hook class which is responsible for managing the replacement  of the global offset entry for the function. When the instance created from SPY is destroyed, the global offset table entry is restored.