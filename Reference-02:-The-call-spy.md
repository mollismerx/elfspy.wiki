Using a hook returned from the _SPY_ macro, a call spy can be created. This counts the number of times a function has been invoked.

```C++
#include "elfspy/Call.h"

void function();
auto function_spy = SPY(&function);
auto function_call = spx::call(function_spy);
...
std::cout << "Number of calls made: " << function_call->count() << std::endl;
```
The return value from _spy::call_ returns a handle that can be interrogated using _count_ for the number of invocations that occur to the function _function_ during the lifetime of the object _function_call_. Use auto as type, as the real type is quite verbose.

To to use the function _\#include Call.h_. 


