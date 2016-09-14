### Member values
To check the values of the class' data members this trick
```C++
#define class struct
#define private public
#define protected public
#include "ClassUnderTest.h"
```
Not all members can be accessed as public without having to write unwanted getters for the sake of the unit test. If the unit test breaks due to an internal class change, this can be deemed acceptable as it is likely the test would need changing as a result of the change.

There are some warnings(reference missing) about the standard being free to reorganise the layout of the order of the different sections, but in practise I have not experienced a compiler that changes the order.

### Constructors
Since it is not possible to take the address of a constructor, the SPY macro will not work to provide a spy or fake on the constructor. A future template <typename T> spy::constructor<T> may or may not happen, as constructors can be found in symbol tables using a similar technique as used with virtual function tables. As a workaround either the members can be altered in the unit test after the constructor has run, or the constructor can be reimplemented in the executable. The linker will choose this version first and ignore the real version in the library.

### Destructors
Same caveats as constructors.
