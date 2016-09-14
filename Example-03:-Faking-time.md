Having shown how to fake a function with a lambda, this example shows how to allow time travel of software. This is done by replacing _time(time_t\*)_ with a fake which calls the original implementation of _time(time_t\*)_ and then adds an offset to the result before returning it. Similar examples can be created for _gettimeofday_ and _clock_gettime_ (unverified at present).

The example below makes the program believe it is 23:59:58 on Dec 31 1999 and sleeps 4 seconds until 00:00:02 on Jan 1 2000.
```C++
#include <time.h>

int main(int argc, char** argv)
{
  spy::initialise(argc, argv);
  time_t time_diff = 0;
  auto time_spy = SPY(&time);
  auto time_changer = [&time_diff, &time_spy](time_t* tloc) -> time_t {
    time_t fake_time = time_spy.invoke_real(tloc) + time_diff; // call time(time_t*) in libc
    if (tloc) {
      *tloc = fake_time;
    }
    return fake_time;
  };
  auto time_fake = spy::fake(time_spy, time_changer);
  // relive Y2K
  struct tm false_time;
  memset(&false_time, 0, sizeof(false_time));
  false_time.tm_sec = 58;
  false_time.tm_min = 59;
  false_time.tm_hour = 23;
  false_time.tm_mday = 31;
  false_time.tm_mon = 11;
  false_time.tm_year = 1999 - 1900;
  false_time.tm_isdst = -1;
  time_t in_the_past = mktime(&false_time);
  time_t now = time(nullptr);
  time_diff = in_the_past - now; // set the time_changer difference
  time_t reported_time = time(nullptr);
  std::cout << ctime(&reported_time) << std::endl;
  sleep(4);
  reported_time = time(nullptr);
  std::cout << ctime(&reported_time) << std::endl;
  return 0;
}
```
Depending on locale, the program will print
```
Fri Dec 31 23:59:58 1999

Sat Jan  1 00:00:02 2000

```
Replacing system calls with fake implementations is a useful way of testing how a program behaves when being returned "rare values" e.g. errors, or times with significant meaning. Automating tests to do this can be a lot easier than staying in the office until midnight or unplugging network cables or putting your finger on spinning disks.