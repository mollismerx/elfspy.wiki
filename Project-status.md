ELFspy is under development. The initial concept has been proven in a previous version. Learning from this a new version is being written now. Additionally ELFspy is dependent on the elf library in glibc, and after an OS upgrade, it broke, so some work is needed to better analyse the glibc and get a more stable solution.

ELFspy is dependent on the [dl_iterate_phdr](https://www.gnu.org/software/gnulib/manual/html_node/dl_005fiterate_005fphdr.html) call in glibc supported on Linux, but not available on a number of platforms (yet).

ELFspy does not work on Windows.

