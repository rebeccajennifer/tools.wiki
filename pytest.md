# pytest

[pytest docs](https://docs.pytest.org/en/stable/contents.html)

## Example

This is an example file testing a utility function from the [Color Scheme Creator] repository.


```python
#_______________________________________________________________________
# File name: test_utils.py
#_______________________________________________________________________

# Defined module from repository
from utilities.color_scheme_utils import GeneralUtils as Utils
#_______________________________________________________________________
class TestConst:
  """
  Contains constants used in tests
  """

  ALL_CAPS_2_CHAR_WITH_0X: str = '0XFF'
  MIX_CAPS_2_CHAR_WITH_0X: str = '0xFf'

  INT_2_CHAR: int = 255

#_______________________________________________________________________
def test_str_hex2int_all_caps_with_0x():
  assert(
    Utils.str_hex_to_int(TestConst.ALL_CAPS_2_CHAR_WITH_0X) ==\
    TestConst.INT_2_CHAR
  )

def test_str_hex2int_mix_caps_with_0x():
  assert(
    Utils.str_hex_to_int(TestConst.MIX_CAPS_2_CHAR_WITH_0X) ==\
    TestConst.INT_2_CHAR
  )
```

### Command

```bash
# Run tests in one file
python -m path/to/test/test_utils.py

# Run all tests in test directory
python -m path/to/test

# Call pytest directly
pytest path/to/test/test_utils.py
pytest path/to/test
```

### Output

#### Passing Output

Run tests in one file:
```
========================= test session starts ==========================
platform linux -- Python 3.12.3, pytest-7.4.4, pluggy-1.4.0
rootdir: /home/flux/git/setup-files/color-scheme-creator
collected 2 items                                                      

test/test_utils.py ..                                            [100%]

========================== 2 passed in 0.01s ===========================
```

Run tests in multiple files:

```bash
========================= test session starts ==========================
platform linux -- Python 3.12.3, pytest-7.4.4, pluggy-1.4.0
rootdir: /home/flux/git/setup-files/color-scheme-creator
collected 3 items                                                      

test/test_rgb_color.py .                                         [ 33%] # <--- 33% of total tests passed
test/test_utils.py ..                                            [100%]

========================== 3 passed in 0.01s ===========================
```

#### Failing Output

For the sake of example, test `test_str_hex2int_all_caps_with_0x` was changed to

```python
def test_str_hex2int_all_caps_with_0x():
  assert(
    Utils.str_hex_to_int(TestConst.ALL_CAPS_2_CHAR_WITH_0X) ==\
    16 # This is the incorrect value
  )
```

```bash
========================= test session starts ==========================
platform linux -- Python 3.12.3, pytest-7.4.4, pluggy-1.4.0
rootdir: /home/flux/git/setup-files/color-scheme-creator
collected 2 items                                                      

test/test_utils.py F.                                            [100%]

=============================== FAILURES ===============================
__________________ test_str_hex2int_all_caps_with_0x ___________________

    def test_str_hex2int_all_caps_with_0x():
>     assert(
        Utils.str_hex_to_int(TestConst.ALL_CAPS_2_CHAR_WITH_0X) ==\
        16 # This is the incorrect value
      )
E     AssertionError: assert 255 == 16
E      +  where 255 = <function GeneralUtils.str_hex_to_int at 0x75bc3bc08400>('0XFF')
E      +    where <function GeneralUtils.str_hex_to_int at 0x75bc3bc08400> = Utils.str_hex_to_int
E      +    and   '0XFF' = TestConst.ALL_CAPS_2_CHAR_WITH_0X

test/test_utils.py:55: AssertionError
======================= short test summary info ========================
FAILED test/test_utils.py::test_str_hex2int_all_caps_with_0x - AssertionError: assert 255 == 16
===================== 1 failed, 1 passed in 0.04s ======================

```

