ELFspy seamlessly treats an address to a virtual function as if it was not virtual. When obtaining a hook to the function, there is no instance dictating polymorphic behaviour, and since the _SPY_ macro refers to one function only, then it is logical that it is the class that was named when the function address was taken.
There is not an official standard for how virtual functions are implemented, but the ELFspy library assumes the common struct.
```C++
struct VirtualFunctionPointer
{
  union
  {
     size_t index_;
     void* poiner_;
  };
  size_t this_pointer_offset;
}
```
This is used as follows: If the least significant bit in _index\__ is zero, then _pointer\__ is a pointer to where the actual non-virtual function address is stored, otherwise the _index\__ is the number of bytes + 1 from the virtual table pointer where the function address is stored. The virtual table pointer is a symbol prefixed with [["TV"|https://mentorembedded.github.io/cxx-abi/abi.html#mangling-special-vtables]] together with the class name. The symbol in the ELF symbol table is
```
_ZTV7MyClass
```
Where the "_Z" prefix means it is mangled, "TV" that it is the virtual table, "7" is the number of letters in the class name and finally the class name.

Multiple inheritance and virtual inheritance are at present untested/unsupported.

Protability remains very low here.
