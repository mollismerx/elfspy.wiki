ELFspy seamlessly treats an address to a virtual function as if it was not virtual. When obtaining a hook to the function, there is no instance dictating polymorphic behaviour, and since the _SPY_ macro refers to one function only, then it is logical that it is the class that was named when the function address was taken.
There is not an official standard for how virtual functions are implemented, but the ELFspy library assumes the common struct.
```C++
struct VirtualFunctionPointer
{
  union
  {
     size_t index_;
     void* address_
  };
  size_t this_pointer_offset;
}
```
This is used as follows: If the least significant bit in _index\__ is zero, then _address\__ is the actual function address, otherwise the _index\__ is the number of bytes + 1 from the virtual table pointer where the function address is stored. The virtual table pointer is a symbol prefixed with [["TV"|https://mentorembedded.github.io/cxx-abi/abi.html#mangling-special-vtables]] followed by the mangled class name.