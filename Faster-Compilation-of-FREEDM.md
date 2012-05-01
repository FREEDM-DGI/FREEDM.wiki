If you're doing any significant amount of development on FREEDM, then you're probably starting to get annoyed with how long it takes to compile the project. Certainly you've spent a fair bit of time just waiting around doing nothing while it compiles. Fortunately, CMake only compiles files if you've changed them or their dependencies, so after your first build compiling goes a lot faster (unless you run `make clean`). But it's still a slow process. This tutorial shows you how I cut my compilation time from 1m49s down to just 40s.

# Multicore Compilation

This is by far the best way to speed up FREEDM compilation. My computer builds FREEDM after a `make clean` in 1m49s using GCC 4.6.2. But you can tell your makefile to utilize a higher number of cores using the `-j` argument. For example, my computer has four cores, so I run `make -j4` instead of simply `make` and FREEDM compiles in just 52s, which is coincidentally 52% faster. There is no disadvantage at all to using this, so unless you're using a single core computer, do so.

# Clang

Consider installing Clang with your system's package manager. Using a compiler that the rest of the team isn't is presented as an option, not a recommendation, and you should only do this if you are comfortable with doing so.

Clang is an open source C++ compiler that compiles FREEDM 23-25% faster than GCC on my computer. Plus, it gives much more helpful error messages, which are alone reason enough to try it out! The disadvantage of Clang is that while it is designed to be compatible with _most_ GNU C++ extensions, it is not compatible with _all_ of them.  But since FREEDM's coding standards prohibit using _any_ of these extensions (with `-Wall` and `-std=c++98`), the risk of compatibility issues with FREEDM is judged to be less than the issues we encounter now with using different versions of GCC.

Although CMake uses your system's default compiler to build projects and your package manager probably did not change it, FREEDM now uses a CMake option that allows you to compile with Clang while leaving GCC as your default compiler. Simply build the CMake files with

    cmake -DCLANG_FLAGS=ON -DGCC_FLAGS=OFF -DCMAKE_CXX_COMPILER="/usr/bin/clang++"

Using one core on my computer, Clang 3.0 compiles FREEDM in 1m22s, compared to 1m49s on GCC 4.6.2.  Using `make -j4`, I am able to compile FREEDM in 40s, which is 63% faster than the 1m49s we started with. Yay!