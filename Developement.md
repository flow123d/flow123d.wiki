This page is not about libraries you may or must have to build Flow123d. 

# Necessary packages
* gfortran - or other F90 fortran compiler 
  - necessary for compiling BLAS and LAPACK distributed with PETSc
  - necessary to compile BDDC library

* g++ (>4.4) - or other C++ compiler
  we want to use new capabilities of C++11 standard as much as possible, in g++ 4.4 there is support for
  - initalizer lists
  - static assertions (compile time assertions)
  - auto-type variables
  - and many others with not so obvious usage 

* cmake (>2.8)
* make

# Optional packages for build
* latex (for generating reference manual yourself)
* doxygen, graphviz (for generating source documentation)
* ATLAS ( build optimized BLAS library)

# Developement packages
* valgrind ( memory access debugging )
* gprof ( profiling )

# Eclipse plugins (for version Indigo)
* Mylyn Task List
* Mylyn Tasks Connector: Trac

* Subversive SVN Integration for the Mylyn Project 
* Subversive SVN Connectors
* SVNKit 1.3.5 Implementation 

* C/C++ Library API Documentation Hover Help 
* GProf Integration 
* Valgrind Tools Integration


