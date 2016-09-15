Hopefully not, but ELFspy is still very new, so in the event something doesn't work please add the information described below.

## Compilation error
State compiler version, make version if needed and the line and error it produced. If related to a function supply the exact function declaration.

## Runtime error
State compiler version, glibc version, OS version and provide output of 
```
readelf -Wa _your_program_ | c++filt
```
and if the function that ELFspy is not working for is in a library also a similar readelf output for the library. Also supply the exact function declaration.