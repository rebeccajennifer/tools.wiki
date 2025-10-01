# Google Benchmark

This page describes how to build a simple program using the Google Benchmark framework.

It is assumed the Google Benchmark libraries have already been built using the instructions stated in this Wiki.

The example program presented here, `factorial-benchmark-test.cpp` will determine performance of two soclutions for calculating the factorial of an integer: an iterative solution and a recursive solution. The [source code](#Sample-Program) can be found at the end of this page.

## Build and Run Program

### Library and Header Locations

1. Note the location of the Google Benchmark libraries, though `libbenchmark_main.a` is not used in this example:

   - `libbenchmark.a`
   - `libbenchmark_main.a`

   **Note:** This location should have been noted when building the Google Benchmark libraries. Use `find` in the Google Benchmark directory to locate.

   ```bash
   find . -name '*.a'
   ```

   The `.a` files might be in the following locations:

   ```bash
   benchmark-1.4.1/build/src
   benchmark-1.4.1/build/src
   ```

1. Note the location of `benchmark/benchmark.h`, the parent of the `benchmark` directory that contains `benchmark.h`. Use `find` in the Google Benchmark or Google Test directory.

   ```bash
   find . -name 'benchmark.h'
   ```

   The header file `benchmark.h` might be in the following locations:

   ```bash
   # If Google Benchmark was built
   benchmark-1.4.1/googletest/googletest/include/gtest/gtest.h
   ```

1. For simplification of the build commands, save the relevant directory paths to environment variables.

   ```bash
   # Path to Google Test built libraries
   export GBENCH_LIB=<path>/<to>/<libbenchmark.a>

   # Path to include directory of benchmark/benchmark.h
   export GBENCH_INC=<benchmark/benchmark.h>/<parent>
   ```

   For example, if `benchmark.h` was found in

   ```bash
   <path to benchmark-1.4.1>/benchmark-1.4.1/include/benchmark/benchmark.h
   ```

   Then the `$GBENCH_INC` environment variable should be set to:

   ```bash
   export GBENCH_INC=<path to benchmark-1.4.1>/include
   ```

### Build and Run

1. Build `test_main.cpp`.

   ```bash
   #_______________________________________________________________________
   # Compile Step
   #_______________________________________________________________________
   # $GBENCH_INC - directory containing benchmark/benchmark.h
   #_______________________________________________________________________
   g++ -std=c++11 -c -I$GBENCH_INC factorial-benchmark-test.cpp

   #_______________________________________________________________________
   # Link Step
   #_______________________________________________________________________
   # $GBENCH_LIB - location of libbenchmark.a
   #_______________________________________________________________________
   g++ factorial-benchmark-test.o -L $GBENCH_LIB -lbenchmark -pthread -o fact-test.out
   ```

1. Run tests.

   ```bash
    ./fact-test.out
   ```

   Console output

   ```gtest

   Running ./fact-test.out
   Run on (4 X 2693.67 MHz CPU s)
   CPU Caches:
     L1 Data 32K (x4)
     L1 Instruction 32K (x4)
     L2 Unified 1024K (x4)
     L3 Unified 39424K (x4)
   ***WARNING*** Library was built as DEBUG. Timings may be affected.
   -----------------------------------------------------------
   Benchmark                    Time           CPU Iterations
   -----------------------------------------------------------
   BENCHMARK_iterative      11219 ns      11178 ns      62694
   BENCHMARK_recursive      36133 ns      35839 ns      19392
   ```

---

## Google Benchmark Options

Use the `--help` command line option when running the test executable to displacy command line options.

```text
benchmark [--benchmark_list_tests={true|false}]
          [--benchmark_filter=<regex>]
          [--benchmark_min_time=<min_time>]
          [--benchmark_repetitions=<num_repetitions>]
          [--benchmark_report_aggregates_only={true|false}
          [--benchmark_format=<console|json|csv>]
          [--benchmark_out=<filename>]
          [--benchmark_out_format=<json|console|csv>]
          [--benchmark_color={auto|true|false}]
          [--benchmark_counters_tabular={true|false}]
          [--v=<verbosity>]
```

---

## Sample Program

This source code contains two implementations to calculate the factorial of an integer and the Google Benchmark code that will determine run time statistics.

```cpp
//______________________________________________________________________
// This file contains a simple benchmark test to compare the performance
// between an iterative and recursive solution for factorial.
//______________________________________________________________________

#include "benchmark/benchmark.h"
#include <stdio.h>

//______________________________________________________________________
// Code to be evaluated. These may exist in another file and included.
//______________________________________________________________________
int iterative_fact(unsigned int num) {
  int fact = 1;

  for (int i = 1; i <= num; i++)
    fact = fact * i;

  return fact;
}


int recursive_fact(unsigned int num) {
  if (num == 0) return 1;

  return num * recursive_fact(num - 1);
}

//______________________________________________________________________
// The benchmark test should have the following prototype format:
//
// static void BENCHMARK_name_of_test(benchmark::State & state)
//______________________________________________________________________
static void BENCHMARK_iterative(benchmark::State &state)
{
  for (auto _ : state)

    //__________________________________________________________________
    // Code evaluated by Google Benchmark
    //__________________________________________________________________
    for (int i = 0; i < 100; i++)
      iterative_fact(i);
    //__________________________________________________________________
}

static void BENCHMARK_recursive(benchmark::State &state)
{
  for (auto _ : state)
    for (int i = 0; i < 100; i++)
      recursive_fact(i);
}

//______________________________________________________________________
// Run the benchmark tests
//______________________________________________________________________
BENCHMARK(BENCHMARK_iterative);
BENCHMARK(BENCHMARK_recursive);
BENCHMARK_MAIN();
```
