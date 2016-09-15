### Purpose
This captures the return value of a function. The return value is captured for each invocation of the function.
### Include file
Result.h
### Instantiation
Using a hook returned from the _SPY_ macro, a result spy can be created using _spy::result(SPY)_ to return on the stack, _spy::new_result(SPY)_ to return on the heap. Replace N with the argument number.
### Methods
The arg spy's methods are accessed with _operator->_.
#### value(size_t n)
Returns the value of the parameter for the nth invocation. _n_ defaults to 0.
#### size()
Number of values captured.
#### begin(), end()
Returns iterators to iterate over collection of captured values.
### Example
```C++
#include "elfspy/Arg.h"

int function();
auto function_spy = SPY(&function);
auto function_result = spy::result(function_spy);
auto function_result_on_heap = spy::new_result(function_spy);
...
std::cout << "Return value of first invocation: " << function_result->value() << std::endl;
```
Use auto as type, as the real type is quite verbose.