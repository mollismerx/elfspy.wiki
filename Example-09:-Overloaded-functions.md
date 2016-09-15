Examples so far have not dealt with overloading. Taking the address of a function requires using the _operator&_ followed by the function name. When more than one function exists with the same name, but different arguments, it is ambiguous which function is meant without specifying the argument types.

Given two functions
```C++
void g(int);
void g();
```
The problem is resolved with a cast.
```C++
void g1_replace(int n);
void g2_replace();

int main(int argc, char** argv)
{
  spy::initialise(argc, argv);
  auto g_int_spy = SPY((void (*)(int))&g);
  auto g_spy = SPY((void (*)())&g);
  auto g_int_fake = spy::fake(g_int_spy, &g1_replace);
  auto g_fake = spy::fake(g_spy, &g2_replace);
  g(1);
  g();
  return 0;
}
```
