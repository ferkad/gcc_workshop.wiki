## Notes on gcc from "An Introduction to GCC for the GNU Compilers gcc and g++" by Brian Gough
### 1.
### 2.
### 3.
### 4. Build library from object files:
Create libhello.a file:  
`ar cr libhello.a hello_fn.o bye_fn.o`  
cr stands for "create and replace"  
To see which object files were used to create the library run:  
`ar t libhello.a`

Compile and link main and library together:  
`gcc -Wall hello_m.c libhello.a -o hello`  
or  
`gcc -Wall -L . main.c -lhello -o hello`  
-L needed to add the current directory to the library search path.  
* [bye_fn.c](https://github.com/ferkad/gcc_workshop/blob/master/bye_fn.c)
* [hello_fn.c](https://github.com/ferkad/gcc_workshop/blob/master/hello_fn.c)
* [hello.h](https://github.com/ferkad/gcc_workshop/blob/master/hello.h)
* [hello_m.c](https://github.com/ferkad/gcc_workshop/blob/master/hello_m.c)

### 5. gprof: program performance measuring tool
Compilation and linking have to be run with -pg parameter:  
`$ gcc -Wall -c -pg collatz.c`  
`$ gcc -Wall -pg collatz.o`  
After running generated executable profiling data is created gmon.out. Next gprof tool can be used:  
`$ gprof a.out  `  
`Flat profile:  `  
`Each sample counts as 0.01 sec  ds.  `  
  `%   cumulative   self              self     total             `  
  `time   seconds   seconds    calls  us/call  us/call  name      `  
  `51.35      0.31     0.31   499999     0.63     1.15  nseq  `  
  `43.07      0.58     0.26 62135400     0.00     0.00  step  `  
   `4.97      0.61     0.03                             frame_dummy  `  
   `1.66      0.62     0.01                             main  `  

Note: The same binary file most likely generate different profiling data each time it is executed. Hence gprof might provide different results.

Implementation of [Collatz Conjecture](https://en.wikipedia.org/wiki/Collatz_conjecture) which is used for profiling purposes:
* [collatz.c](https://github.com/ferkad/gcc_workshop/blob/master/collatz.c)

### 6. gcov: code coverage tool    
`$ gcc -Wall -fprofile-arcs -ftest-coverage cov.c`  
After running generated executable several files are created. Next gcov can be used to generate code coverage report file:  
`$ gcov cov.c  `  
`$ cat cov.c.gcov `  

* [cov.c](https://github.com/ferkad/gcc_workshop/blob/master/cov.c)  
* [generated report](https://github.com/ferkad/gcc_workshop/blob/master/cov.c.gcov)  