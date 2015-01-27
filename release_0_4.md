* The code base uses more C++11 features. This makes the code easier to maintain.
* removed Boost as depdendency
* a new more robust system for replacing primops
* LEA, global, array
* array SSA-values
* strings
* more local optimizations
* analysis to finde free variables
* tool to generate Impala intrinsics from LLVM intrinsics
* experimental CUDA/NVVM back-end
* experimental OpenCL/SPIR back-end
* RK's vectorizer 
* importer
* lambda lift phase + cloning
* Impala's syntax has been updated to look more like Rust. This is an ongoing effort. Upcoming release will update the syntax even more.
* Impala now features some simple type inference.
* Thorin and Impala got support for definite and indefinite arrays.

TODO

* fast types
* partial eval