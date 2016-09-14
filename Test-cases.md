These are test cases to be written. Some of them are implicitly contained in the examples, but many more need to be written. Doctors make the worst patients, teachers make the worst students, and at the moment this is a library for unit testing without any unit tests. But there is a plan :-)

#### Test a function is used in the ELF object itself
There will be an entry in .rela.plt, .dynsym and .symtab. The .rela.plt is address the GOT entry for the ELF object.

#### Test a function is NOT used in the ELF object itself
There will be no entry in .rela.plt but in .dynsym and .symtab. There will be no GOT entry for the ELF object.

#### Test a gnu indirect function
STT_GNU_IFUNC type. _time(time_t*)_ is an example.

#### Test signatures
- function
- non-const method
- const method
- volatile method
- const volatile method
- method & (non-move method)
- method && (move method)

#### Test virtual/non virtual methods

#### Test all argument types
In particular with use of spy::arg<N>
- pass by value
- pass by reference
- pass by rvalue reference
- pass by pointer
- pass by const reference
- pass by const pointer
- pass by pointer const
- pass by const pointer const

#### Test all return types
In particular with use of spy::result
Same types as above.

#### Test in 32 and 64 bit
Ensure all test cases pass with 32 and 64 bit.

#### Test scalability
Apply ELFspy to a whopping large project and fix where it sucks.