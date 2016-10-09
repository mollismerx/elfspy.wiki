Normally the ELFspy library will produce no output. However, as unexpected conditions may occur, there are sometimes when ELFspy will output an error message, when failing to proceed as expected. By default, these errors are reported on stderr. To allow integration with other unit testing frameworks, ELFspy output can be redirected as in the following example.

```C++
#include "elfspy/Error.h"
spy::set_reporter([&](const char* text) {
  std::cout << "ELFspy: " << text << std::endl;
});
```    
