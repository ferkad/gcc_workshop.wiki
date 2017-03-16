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