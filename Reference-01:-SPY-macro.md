The _SPY_ macro provides a hook into the global offset tables(one for each library and one for the executable) where the function address is stored. Each library that uses a function from a shared object library, will contain an indirect address which it jumps via, in order to execute the function. The SPY macro changes the address to redirect the function call for its own purposes. _SPY_ also creates a unique type for the function as a template class instance using a function pointer containing the function address. The function address is the single address of the source code and not the address of the global offset table entries (which are often more than one).

To use the _SPY_ macro first ELFspy must first be initialised as follows:
```C++
int main(int argc, char** argv)
{
  spy::initialise(argc, argv);
  // ...
```
### Include file
SPY.h
### Methods
#### invoke_real(...)
Invokes the original function being spied on. The arguments passed must correspond to the original function's signature.
### Example
The SPY macro is used as follows:
```C++
auto function_spy = SPY(&function);
```
The returned variable _function_spy_ is a handle to the hook which can be used to create spies, fakes, profilers and more. At this point in time the _SPY_ macro has already replaced the entries in the global offset tables indirecting the function call to go via its own thunk, where it can run spies before (and after) executing the real function implementation. When _function_spy_ is destroyed, the global offset table entries are restored to their original vaiues.

Using _auto_ as type for _function_spy_ saves typing a very long-winded implementation specific type, which may or may not change in the future. This is a common pattern for all the functions that create handles in ELFspy.

Two instances returned from _SPY_ for the same function represent the same data. As the unique type for the function only works with static class members, any changes made to either is visible from both. 