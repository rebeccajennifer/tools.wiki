# Google Testing Frameworks

This set of pages describes how to implement Google testing frameworks into a minimal program.

**Note:** The Google Benchmark and Google Test libraries were built using `cmake` version 3.28.3.

## Download

Tool | Git Repository
-|-
Google Test      | [https://github.com/google/googletest](https://github.com/google/googletest)
Google Benchmark | [https://github.com/google/benchmark](https://github.com/google/benchmark)

## Build Libraries

### Google Benchmark and Google Test

Google Benchmark depends on Google Test, so building Google Benchmark will also build Google Test.

1. Build steps

   ```bash

   # Clone Google Test and Google Benchmark
   git clone https://github.com/google/googletest.git
   git clone https://github.com/google/benchmark.git
   
   # Rename and move Google Test directory
   # Rename is necessary for cmake to find it
   mv googletest benchmark/googletest

   # Create build directory in benchmark directory
   mkdir benchmark/build

   # Navigate to build directory
   cd benchmark/build

   # Run cmake on benchmark directory
   cmake ..

   # Build
   make
   ```

1. Make note of location of built libraries to be used in build commands for test code.

   ```bash
   find . -name '*.a'
   ```

   You might find the `.a` files in these locations.

   ```text
   benchmark-1.4.1/build/src/libbenchmark.a
   benchmark-1.4.1/build/src/libbenchmark_main.a
   benchmark-1.4.1/build/googletest/googlemock/gtest/libgtest.a
   benchmark-1.4.1/build/googletest/googlemock/gtest/libgtest_main.a
   benchmark-1.4.1/build/googletest/googlemock/libgmock.a
   benchmark-1.4.1/build/googletest/googlemock/libgmock_main.a
   benchmark-1.4.1/build/test/liboutput_test_helper.a
   ```

## Google Test

1. Follow these steps to build the Google Test libraries without Google Benchmark.

   ```bash
   git clone https://github.com/google/googletest.git

   # Create build directory and navigate to it
   mkdir googletest/build

   cd gtest/build

   # Run cmake on googletest root
   # (one directory up from build)
   cmake ..

   # Build Google Test libraries
   make
   ```

1. Make note of location of built libraries to be used in build commands for test code.

   ```
   find . -name '*.a'
   ```

   You might find the `.a` files in these locations.

   ```text
   gtest-1.8.1/build/googlemock/gtest/libgtest.a
   gtest-1.8.1/build/googlemock/gtest/libgtest_main.a
   gtest-1.8.1/build/googlemock/libgmock.a
   gtest-1.8.1/build/googlemock/libgmock_main.a
   ```

### Using Clang

If using a clang for your test code, you must build the Google Test libraries with clang. Note that the author was unable to run Google Test using clang.

#### CMake Options

When building the Google Test libraries, use the following options to use clang.

```bash
cmake -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_CXX_FLAGS="-Wno-error=maybe-uninitialized" ..
```
