## Call
### Purpose
This counts the number of times a function has been invoked.
### Include file
Call.h
### Instantiation
Using a hook returned from the _SPY_ macro, a call spy can be created using _spy::call(SPY)_ to return on the stack, _spy::new_call_(SPY) to return on the heap.
### Methods
The call spy's methods are accessed with _operator->_.
#### count()
Returns the number of times that the number of invocations that occur to the function spied on during the lifetime of the object.
### Example
```C++
#include "elfspy/Call.h"

void function();
auto function_spy = SPY(&function);
auto function_call = spy::call(function_spy);
auto function_call_on_heap = spy::new_call(function_spy);
...
std::cout << "Number of calls made: " << function_call->count() << std::endl;
```
Use auto as type, as the real type is quite verbose.