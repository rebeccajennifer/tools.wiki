# Google Test

This page describes how to build a simple program using the Google Test framework.

## Example Program

Create a simple program named `test_main.cpp`

```cpp
#include "gtest/gtest.h"

int inc_fun(int a)
{
  return a + 1;
}

TEST(TestFamily, FunTest)
{
  ASSERT_TRUE(inc_fun(3) == 4);
}

int main(int argc, char* argv[])
{
  ::testing::InitGoogleTest(&argc, argv);
  return RUN_ALL_TESTS();
}
```

## Build and Run Program

1. Note the location of the Google Test libraries, though only `libgtest.a` is used in this example.

   - `libgtest.a`
   - `libgtest_main.a`
   - `libgmock.a`
   - 'libgmock_main.a`

   **Note:** This location should have been noted when building the Google Test libraries. Use `find` in the Google Benchmark or Google Test directory to locate.

   ```bash
   find . -name '*.a'
   ```

   The `.a` files might be in the following locations:

   ```bash
   # If Google Benchmark was built
   benchmark/build/lib/libgtest.a

   # If Google Test was built without Google Benchmark
   googletest/build/googlemock/gtest/libgtest.a
   ```

1. Note the location of `gtest/gtest.h`, the parent of the `gtest` directory that contains `gtest.h`. Use `find` in the Google Benchmark or Google Test directory.

   ```bash
   find . -name 'gtest.h'
   ```

   The header file `gtest.h` might be in the following locations:

   ```bash
   # If Google Benchmark was built
   benchmark/googletest/googletest/include/gtest/gtest.h

   # If Google Test was built without Google Benchmark
   googletest/include/gtest/gtest.h
   ```

1. For simplification of the build commands, save the relevant directory paths to environment variables.

   ```bash
   # Path to directory containing libgtest.a
   export GTEST_LIB=<path>/<to>/<libgtest.a>/<parent directory>

   # Path to include directory of gtest/gtest.h
   export GTEST_H=<path>/<to>/<gtest directory>/<parent directory>
   ```

   For example, if `gtest.h` was found in

   ```bash
   <path to benchmark>/googletest/googletest/include/gtest/gtest.h
   ```

   Then the `$GTEST_H` environment variable should be set to:

   ```bash
   export GTEST_H=<path to benchmark>/googletest/googletest/include/
   ```

   Similarly, if `libgtest.a` was found in

   ```bash
   <path to benchmark>/googletest/googletest/include/gtest/gtest.h
   ```

   Then the `$GTEST_H` environment variable should be set to:

   ```bash
   export GTEST_H=<path to benchmark>/googletest/googletest/include/
   ```

1. Build `test_main.cpp`.

   ```bash
   #_______________________________________________________________________
   # Compile Step
   #_______________________________________________________________________
   # $GTEST_H is the location of gtest/gtest.h as indicated in code
   #_______________________________________________________________________
   g++ -std=c++11 -c -I$GTEST_H test_main.cpp

   #_______________________________________________________________________
   # Link Step
   #_______________________________________________________________________
   # $GTEST_LIB is the location of libgtest.a
   #_______________________________________________________________________
   g++ test_main.o -L$GTEST_LIB -lgtest -pthread -o test.out
   ```

1. Run tests.

   ```bash
    ./test.out
   ```

   Console output

   ```bash
   [==========] Running 1 test from 1 test case.
   [----------] Global test environment set-up.
   [----------] 1 test from TestFamily
   [ RUN      ] TestFamily.FunTest
   [       OK ] TestFamily.FunTest (0 ms)
   [----------] 1 test from TestFamily (0 ms total)

   [----------] Global test environment tear-down
   [==========] 1 test from 1 test case ran. (0 ms total)
   [  PASSED  ] 1 test.
   ```

---

## Google Test Options

Display all command line options with the `--help` argument when running your test executable, `test.out` in this example.

Command

```bash
# test.out is a placeholder for the name of the built executable
./test.out --help
```

Help output

```text
This program contains tests written using Google Test. You can use the
following command line flags to control its behavior:

Test Selection:
  --gtest_list_tests
      List the names of all tests instead of running them. The name of
      TEST(Foo, Bar) is "Foo.Bar".
  --gtest_filter=POSTIVE_PATTERNS[-NEGATIVE_PATTERNS]
      Run only the tests whose name matches one of the positive patterns but
      none of the negative patterns. '?' matches any single character; '*'
      matches any substring; ':' separates two patterns.
  --gtest_also_run_disabled_tests
      Run all disabled tests too.

Test Execution:
  --gtest_repeat=[COUNT]
      Run the tests repeatedly; use a negative count to repeat forever.
  --gtest_shuffle
      Randomize tests' orders on every iteration.
  --gtest_random_seed=[NUMBER]
      Random number seed to use for shuffling test orders (between 1 and
      99999, or 0 to use a seed based on the current time).

Test Output:
  --gtest_color=(yes|no|auto)
      Enable/disable colored output. The default is auto.
  --gtest_print_time=0
      Don't print the elapsed time of each test.
  --gtest_output=(json|xml)[:DIRECTORY_PATH/|:FILE_PATH]
      Generate a JSON or XML report in the given directory or with the given
      file name. FILE_PATH defaults to test_details.xml.
  --gtest_stream_result_to=HOST:PORT
      Stream test results to the given server.

Assertion Behavior:
  --gtest_death_test_style=(fast|threadsafe)
      Set the default death test style.
  --gtest_break_on_failure
      Turn assertion failures into debugger break-points.
  --gtest_throw_on_failure
      Turn assertion failures into C++ exceptions for use by an external
      test framework.
  --gtest_catch_exceptions=0
      Do not report exceptions as test failures. Instead, allow them
      to crash the program or throw a pop-up (on Windows).

Except for --gtest_list_tests, you can alternatively set the corresponding
environment variable of a flag (all letters in upper-case). For example, to
disable colored text output, you can either specify --gtest_color=no or set
the GTEST_COLOR environment variable to no.

For more information, please read the Google Test documentation at
https://github.com/google/googletest/. If you find a bug in Google Test
(not one in your own code or tests), please report it to
<[googletestframework@googlegroups.com](mailto:googletestframework@googlegroups.com)>.
```