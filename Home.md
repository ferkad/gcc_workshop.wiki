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

### 7. Build process
`// hello.c`  
`#include <stdio.h>`

`int main (void)`  
`{`  
  `printf ("Hello, world!\n");`  
  `return 0;`  
`}`  
In order to create executable file from the above code gcc performs 4 steps:
* preprocessing - expanding macros  
`$ cpp hello.c > hello.i`  
hello.i contains source code with all macros expanded. stdio.h header file is copied to hello.i.  
* compilation - from preprocessed source code to assembly language for a specific processor  
`$ gcc -Wall -S hello.i`  
Part of generated assembly code:  
`main:`  
`.LFB0:`  
`        .cfi_startproc`  
`        pushq   %rbp`  
`        .cfi_def_cfa_offset 16`  
`        .cfi_offset 6, -16`  
`        movq    %rsp, %rbp`  
`        .cfi_def_cfa_register 6`  
`        movl    $.LC0, %edi`  
`        call    puts`  
`        movl    , %eax`  
`        popq    %rbp`  
`        .cfi_def_cfa 7, 8`  
`        ret`  
`        cfi_endproc`  
It is worth noting that it contains a call to the external function puts.  
* assembly - from assembly language to machine code  
`as hello.s -o hello.o`  
Addresses of the external functions(puts in this case) are left undefined by the assembler.  
* linking - to create the final executable  
`gcc hello.o `  
Object files are merged into one file and addresses of the external functions are resolved.  

### 6. Examination of compiled files   
`$ gcc -Wall -fprofile-arcs -ftest-coverage cov.c`  
* The `file` command looks at the contents of an object file or executable and determines some of its characteristics
`$ file a.out `
`a.out: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=75fa91073b79e84a4f669b918e2c365cb6c977a6, stripped`
`ELF` - Executable and Linking Format: internal format of the executable file  
`64-bit` - word size  
`LSB` - compiled for a platform with least significant byte first word-ordering  
`x86-64` - processor architecture  
`version 1 (SYSV)` - version of the internal format of the file  
`dynamically linked` - the executable uses shared libraries
`not stripped` - the executable contains a symbol table. It can be removed with the strip command
* Examining the symbol table
Symbol table contains the location of functions and variables. Additionally, if file is compiled for debugging(-g parameter) symbol table also contains the names and source code line-numbers of functions and variables. A ‘T’ in the second column indicates a function that is defined in the object file, while a ‘U’ indicates a function which is undefined (and should be resolved by linking against another object file).  
* Finding dynamically linked libraries  
If program is compiled using shared libraries it needs to load those libraries dynamically at run-time in order to call external functions. `ldd` command displays a list of the shared libraries used by the program.  
`$ ldd a.out `  
`linux-vdso.so.1 =>  (0x00007ffd8ad5b000)`  
`libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fd0d3234000)`  
`/lib64/ld-linux-x86-64.so.2 (0x000055c57f695000)`  






