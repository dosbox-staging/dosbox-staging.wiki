# Intel Compiler Setup and Usage Tips

### Background

Intel's proprietary compiler (ICC) generates optimized code for IA-32 and Intel 64 architectures, and non-optimized code for non-Intel but compatible processors, such as certain AMD processors [[Wikipedia Intel C++ Compiler](https://en.wikipedia.org/wiki/Intel_C%2B%2B_Compiler)].

### Context to dosbox-staging

Of notable value is that ICC generates helpful reports for why it could (or couldn't) optimize or vectorize a particular chunk of code or loop. These reports, combined with its [Advisor](https://software.intel.com/content/www/us/en/develop/tools/advisor.html) tool, can provide insight on how to make small adjustments that allow GCC, Clang, and the Visual Studio (compilers we _do_ care about) to better optimize the code.

For example, ICC's reports lead to a handful of small changes in the GUS feature branch that resulted in all but one data-processing loop being vectorized (the remaining loop is inter-dependent and cannot be unrolled). The GUS feature branch was roughly three-fold more CPU-intensive due to its extensive use floating-point math to retain dynamic range in the signal versus the original bit-shifting and truncating code.  After vectorizing, the GUS feature branch is now 12% faster than the bit-shifting code, simply leveraging the SIMD registers to perform between 4 and 8 floating point calculations per iteration. 

## Acquiring ICC for Linux

Intel allows their compiler to be used for non-commercial purposes.
Fill out the application here: https://registrationcenter.intel.com/en/forms/?programid=OPNSRC&productid=2908 , and Intel will respond within a week with your license.

## Installing the Compiler

After receiving your license number:
1. Download the full installer
1. Untar it and launch its installer using `sudo bash install-gui.sh`
1. Paste in your license when asked
1. Disable features to save space, if desired.  For example, I typically disable IA32, threaded building blocks, MKL, deep learning, cluster, fortran support, GDB, and Python. I enable x86-64 C++ compiler, Advisor, and Tuning Profiler.
1. Allow it to install to its default location, /opt/intel`.

## Using the Compiler

Once installed in `opt/intel`, you can now build dosbox-staging using ICC:

1. **Debug** build: ./script/build.sh -c icc -t debug
1. **Release** build: ./script/build.sh -c icc -t release
1. **Optimization info** build: ./script/build.sh -c icc -t optinfo

In the last case, each `.c` and `.cpp` file will have an `.optrpt` sitting along side it.

### Using the Optimization Report


