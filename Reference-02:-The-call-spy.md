## Call
### include file
Call.h
### Purpose
Using a hook returned from the _SPY_ macro, a call spy can be created. This counts the number of times a function has been invoked.

### Methods
The call spy's methods are accessed with _operator->_.
#### count
Returns the number of times that 

```C++
#include "elfspy/Call.h"

void function();
auto function_spy = SPY(&function);
auto function_call = spy::call(function_spy);
auto function_call_on_heap = spy::new_call(function_spy);
...
std::cout << "Number of calls made: " << function_call->count() << std::endl;
```
The return value from _spy::call_ returns a handle that can be interrogated using _count_ for the number of invocations that occur to the function _function_ during the lifetime of the object _function_call_. Use auto as type, as the real type is quite verbose.

The return value from _spy::call_ lives on the stack. To allocate a call spy on the heap the corresponding _spy::new\_call_ can be used.

To to use the function _\#include Call.h_. 


