The SPY macro is part of the core that makes ELFspy work. It replaces the entry of a function in the global offset table with an entry to its own function that "does some work" before forwarding to the original replaced entry or it can be instructed to forward to a completely different function (a fake) which only simulates the original.
The SPY macro takes an address of a function returns an instance that acts as a Hook for each function passed to it. This instance controls the replacing of the original global offset table entry and the restoring of it, and allows spies to be added before the function is invoked by a caller.
To provide a separate instance for each function the SPY passes the function address as a template parameter thus generating a unique type for the function. Static data members of this type are used to maintain information on how it is being tested.
When using a function address as a template parameter it is necessary that the template define the argument types before the function pointer is used. This can be very verbose and not generic to the number of arguments or types as shown.
```C++
template <typename R, typename A, R (*FUNC)(A)> class Function;
```
the SPY macro side steps all this verbosity and very simply only requires the address of the function, no matter its signature. This is accomplished using some overloading, variadic template arguments and nested templates in templates. The following attempts to disentable this. First the definition of the SPY macro.
```C++
#define SPY(F) decltype(spy::impl::create(F))::Instance<F>()
```
