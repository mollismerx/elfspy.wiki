Measuring the execution time of a function and perhaps storing it for later analysis is supported by ELFspy. The following example measures the duration of the functions from previous examples _add()_ in _f()_. 
```C++
int main(int argc, char** argv)
{
  spy::initialise(argc, argv);
  auto add_spy = SPY(&add);
  auto add_profiler = spy::profiler(add_spy);
  int rv = f();
  int run = 0;
  for (auto duration : add_profiler) {
    std::cout << ++run << ": " << duration << " nanoseconds" << std::endl;
  }
  return 0;
}
```
An example of this program output is
```
1: 15446 nanoseconds
2: 10581 nanoseconds
```
The advantage of using ELFspy for profiling is that profiling can be done selectively, and can also be activated/deactivated during run time. (Future idea: Build a run-time profiler and a menu of the symbol table to measure production systems).

The ELFspy profiler uses _clock_gettime(CLOCK_REALTIME)_ to measure time. ELFspy is open to alternative implementations (e.g. using clock ticks), which can be added without needing to modify ELFspy.

Installing a fake after a profiler removes the profiler, instead the fake must be installed first.
 