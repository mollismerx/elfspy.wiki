Spying is one side of the ELFspy, faking is another. An original implementation can be replaced by another implementation altogether. This can be very useful for testing in isolation, severing a piece of code from a component that is not available, or shared and unreliable, during test.

Continuing with the functions defined in Example 1, the following function is added 
```C++
int sub(int a, int b)
{
  return a - b;
}
```
This can be used to replace add() inside of f()
