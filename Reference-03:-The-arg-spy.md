### Purpose
This captures the value of a parameter passed to a function argument. The argument is captured for each invocation of the function.
### Include file
Arg.h
### Instantiation
Using a hook returned from the _SPY_ macro, an arg spy can be created using _spy::arg<N>(SPY)_ to return on the stack, _spy::new_arg<N>(SPY)_ to return on the heap. Replace N with the argument number.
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

void function(int x, double y);
auto function_spy = SPY(&function);
auto function_int_arg = spy::arg<0>(function_spy);
auto function_double_arg = spy::arg<1>(function_spy);
auto function_arg_on_heap = spy::new_arg<0>(function_spy);
...
std::cout << "Value of first argument in first invocation: " 
          << function_int_arg->value() << std::endl;
```
Use auto as type, as the real type is quite verbose.