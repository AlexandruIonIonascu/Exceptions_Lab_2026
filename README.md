# Python Lab — Exception Handling & Unit Testing

In this 90-minute combined lab, you will practice two essential Python skills: **exception handling** (`try`, `except`, `else`, `finally`, `raise`) and **automated unit testing** (`unittest`).  
Each topic starts with a **5-minute live demo**, followed by **3 core exercises** per topic and **2 optional bonus exercises** if you finish early.

By the end of this session, you will be able to:

- Catch and handle runtime errors safely with `try` / `except` / `else` / `finally`
- Validate inputs and trigger custom error messages using `raise`
- Write and run automated unit tests using Python's built-in `unittest` module
- Test normal values, booleans, floating-point results, boundary values, and raised exceptions

---

## ⏱️ Lab Structure & Suggested Time Budget (90 Minutes)

| Block | Folder / Files | Suggested Time |
| --- | --- | --- |
| **Demo 1** — Exception Handling Quick Demo | — | ~5 min |
| **Part 1 — Exceptions (Core: 3 Exercises)** | `Part1_Exceptions/1_division.py`, `2_else.py`, `3_raise.py` | ~30 min |
| **Demo 2** — `unittest` Quick Demo | — | ~5 min |
| **Part 2 — Unit Testing (Core: 3 Exercises)** | `Part2_UnitTests/Exercise1_Add` – `Exercise3_SafeDivide` | ~30 min |
| **Part 3 — Optional Bonus (2 Exercises)** | `Part3_Optional/Exceptions_Ex4`, `Part3_Optional/UnitTests_Ex4_Grading` | ~20 min |

---

## 📁 Repository Structure

```text
Lab10_Exceptions_and_UnitTests/
├── .gitignore
├── README.md
├── Part1_Exceptions/
│   ├── 1_division.py
│   ├── 2_else.py
│   └── 3_raise.py
├── Part2_UnitTests/
│   ├── Exercise1_Add/
│   │   ├── mathexercise.py
│   │   └── test_math.py
│   ├── Exercise2_IsEven/
│   │   ├── IsEven.py
│   │   └── test_is_even.py
│   └── Exercise3_SafeDivide/
│       ├── divide.py
│       └── test_divide.py
└── Part3_Optional/
    ├── Exceptions_Ex4/
    │   └── 4_int.py
    └── UnitTests_Ex4_Grading/
        ├── grading.py
        └── test_grading.py
```

---

## 🔧 Useful Documentation

Keep these references open while working on the exercises:

- **Python `try` / `except` / `else` / `finally` / `raise` (W3Schools)**: https://www.w3schools.com/python/python_try_except.asp
- **Errors and Exceptions (Official Python Docs)**: https://docs.python.org/3/tutorial/errors.html
- **Built-in Exceptions (`ValueError`, `ZeroDivisionError`)**: https://docs.python.org/3/library/exceptions.html
- **Python `unittest` Framework (Official Python Docs)**: https://docs.python.org/3/library/unittest.html
- **Python `unittest` Tutorial (GeeksforGeeks)**: https://www.geeksforgeeks.org/python/unit-testing-python-unittest/

---

## 🟦 Part 1 — Exception Handling (Core)

> Folder: `Part1_Exceptions/`  
> **Goal:** Complete all three exercises in Part 1 during the lab.

### 📌 Concept Box — `try` / `except` / `else` / `finally` / `raise`

- **`try`**: Wrap code that *might fail* (e.g. converting user input, dividing numbers).
- **`except SomeError`**: Catch and handle a specific error type (e.g. `ValueError`, `ZeroDivisionError`). Use `except ValueError as e:` if you want to print the error message.
- **`else`**: Runs **only if no exception** occurred in the `try` block (keeps normal success logic separate from error handling).
- **`finally`**: Runs **no matter what happens** (success, caught error, or even right before a `return`) — ideal for cleanup or status messages.
- **`raise`**: Manually triggers an exception when you detect an invalid state yourself (e.g. `raise ValueError("Age must be a positive integer!")`).

---

### 🟦 Exercise 1 — Safe Division (`Part1_Exceptions/1_division.py`)

**Task:**  
Ask the user for a numerator and a denominator and attempt to divide them. Handle invalid (non-numeric) input and division by zero with error messages. If division succeeds, print the result inside the `else` block. Always print `"Operation finished."` inside the `finally` block.

**Sample interaction:**

```text
Enter the numerator: 12
Enter the denominator: 3
Division successful! Result: 4.0
Operation finished.
```

```text
Enter the numerator: 10
Enter the denominator: zero
Error: You must enter numeric values.
Operation finished.
```

**Hints:**

1. Inside a `try` block, read both inputs, convert them to `float`, and compute `numerator / denominator`.
2. Add an `except ValueError:` block to print a clear message when the user enters non-numeric text.
3. Add an `except ZeroDivisionError:` block to print a clear message when the denominator is `0`.
4. Add an `else:` block that prints `"Division successful! Result: ..."` using the calculated result.
5. Add a `finally:` block that always prints `"Operation finished."`.

**Links:** https://www.w3schools.com/python/python_try_except.asp | https://docs.python.org/3/tutorial/errors.html#handling-exceptions | https://docs.python.org/3/tutorial/errors.html#defining-clean-up-actions | https://docs.python.org/3/library/exceptions.html

---

### 🟦 Exercise 2 — Using `else` After a Successful `try` (`Part1_Exceptions/2_else.py`)

**Task:**  
Ask the user for an integer and attempt to convert the input with `int()`. If conversion succeeds, print `"Conversion successful!"` inside the `else` block. If it fails, catch the error and print an error message. Always print `"Attempt finished."` inside the `finally` block.

**Sample interaction:**

```text
Enter an integer: 42
Conversion successful!
Attempt finished.
```

```text
Enter an integer: hello
Error: That is not an integer.
Attempt finished.
```

**Hints:**

1. Place `input("Enter an integer: ")` and `int(...)` inside a `try` block.
2. Catch `ValueError` in an `except ValueError:` block and print `"Error: That is not an integer."`.
3. Put `print("Conversion successful!")` inside the `else:` block so it runs only when conversion succeeds.
4. Put `print("Attempt finished.")` inside the `finally:` block so it always runs at the end.

**Links:** https://www.w3schools.com/python/python_try_except.asp | https://docs.python.org/3/tutorial/errors.html#handling-exceptions | https://docs.python.org/3/tutorial/errors.html#defining-clean-up-actions

---

### 🟦 Exercise 3 — Using `raise` for Custom Validation (`Part1_Exceptions/3_raise.py`)

**Task:**  
Define a function `check_age(age)` that verifies `age` is a positive integer, raises `ValueError("Age must be a positive integer!")` if not, and returns `True` if valid. Then, inside a `try` block, ask the user for their age, convert it to an `int`, validate it with `check_age()`, and print `"Age accepted."` on success. Catch `ValueError as e` and print the error message.

**Sample interaction:**

```text
Enter your age: 25
Age accepted.
```

```text
Enter your age: -5
Error: Age must be a positive integer!
```

**Hints:**

1. **Function `check_age(age)`**:
   - Check whether `age` is an `int` (using `isinstance(age, int)`) and strictly greater than `0`.
   - If the check fails, execute `raise ValueError("Age must be a positive integer!")`.
   - Otherwise, `return True`.
2. **Main `try` / `except` block**:
   - Inside `try`, read the user's input, convert it with `int()`, call `check_age(age)`, and print `"Age accepted."`.
   - Catch both invalid-integer conversions and your custom error with `except ValueError as e:` and print the error message (e.g. `print(f"Error: {e}")` or `print(e)`).

**Links:** https://docs.python.org/3/tutorial/errors.html#raising-exceptions | https://www.w3schools.com/python/python_try_except.asp | https://www.w3schools.com/python/ref_func_isinstance.asp

---

## 🟦 Part 2 — Unit Testing with `unittest` (Core)

> Folder: `Part2_UnitTests/`  
> **Goal:** Complete all three unit-testing exercises in Part 2 during the lab. The functions to test are already implemented — you only write the tests.

### 📌 Concept Box — `unittest` Basics & How to Run Tests

A minimal test file structure:

```python
import unittest
from my_module import my_function


class TestMyFunction(unittest.TestCase):
    def test_example_case(self):
        self.assertEqual(my_function(2), 4)


if __name__ == "__main__":
    unittest.main()
```

**Common assertions used in this lab:**

| Assertion | What it checks |
| --- | --- |
| `self.assertEqual(a, b)` | `a == b` |
| `self.assertTrue(x)` / `self.assertFalse(x)` | `bool(x)` is `True` / `False` |
| `self.assertAlmostEqual(a, b)` | `a` and `b` are approximately equal (for floats) |
| `with self.assertRaises(SomeError):` | The indented code raises `SomeError` (also works as `self.assertRaises(SomeError, func, arg1, arg2)`) |

**How to run your tests:**  
Every test method **must** start with `test_`. Always `cd` into the specific exercise folder first so Python can import the local module cleanly, then run either command:

```bash
python -m unittest -v
# or run the test file directly:
python test_<name>.py
```

---

### 🟦 Exercise 1 — Testing `add(a, b)` (`Part2_UnitTests/Exercise1_Add/`)

- **Module (provided):** `mathexercise.py` (`add(a, b)`)
- **Tests (your work):** `test_math.py`

**Task:**  
Write unit tests inside `TestAddFunction` to verify `add(a, b)` for:

- two positive numbers
- two negative numbers
- one positive and one negative number

**Hints:**

1. Open `test_math.py` and replace `pass` inside `TestAddFunction` with your test methods.
2. Give each method a descriptive name starting with `test_`, such as `test_add_positive_numbers`, `test_add_negative_numbers`, and `test_add_mixed_numbers`.
3. Use `self.assertEqual(add(...), expected)` in each test method.

**Run:**

```bash
cd Part2_UnitTests/Exercise1_Add
python -m unittest -v
# or: python test_math.py
```

**Links:** https://docs.python.org/3/library/unittest.html#basic-example | https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertEqual | https://www.geeksforgeeks.org/python/unit-testing-python-unittest/

---

### 🟦 Exercise 2 — Testing `is_even(n)` (`Part2_UnitTests/Exercise2_IsEven/`)

- **Module (provided):** `IsEven.py` (`is_even(n)`)
- **Tests (your work):** `test_is_even.py`

**Task:**  
Write unit tests inside `TestIsEven` to verify:

- `is_even(2)` → `True`
- `is_even(0)` → `True`
- `is_even(7)` → `False`
- `is_even(-4)` → `True`

**Hints:**

1. Replace `pass` inside `TestIsEven` with clear `test_*` methods (e.g. `test_even_positive_number`, `test_zero_is_even`, `test_odd_number`, `test_negative_even_number`).
2. Use `self.assertTrue(is_even(...))` for even inputs (`2`, `0`, `-4`) and `self.assertFalse(is_even(...))` for odd inputs (`7`).

**Run:**

```bash
cd Part2_UnitTests/Exercise2_IsEven
python -m unittest -v
# or: python test_is_even.py
```

**Links:** https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertTrue | https://docs.python.org/3/library/unittest.html#assert-methods | https://www.geeksforgeeks.org/python/unit-testing-python-unittest/

---

### 🟦 Exercise 3 — Testing `safe_divide(a, b)` & Exceptions (`Part2_UnitTests/Exercise3_SafeDivide/`)

- **Module (provided):** `divide.py` (`safe_divide(a, b)` — returns `a / b`, or raises `ValueError("Division by zero is not allowed")` when `b == 0`)
- **Tests (your work):** `test_divide.py`

**Task:**  
Write unit tests inside `TestSafeDivide` to verify:

- `safe_divide(10, 2)` → `5.0`
- `safe_divide(0.5, 0.1)` → approximately `5.0` (using `assertAlmostEqual`)
- `safe_divide(5, 0)` raises `ValueError` (using `assertRaises`)

**Hints:**

1. Use `self.assertEqual(safe_divide(10, 2), 5.0)` for exact integer division.
2. Floating-point arithmetic can introduce tiny rounding inaccuracies, so use `self.assertAlmostEqual(safe_divide(0.5, 0.1), 5.0)`.
3. To test the exception, use either the context manager form (`with self.assertRaises(ValueError): safe_divide(5, 0)`) or the functional form (`self.assertRaises(ValueError, safe_divide, 5, 0)`).
4. Optional: capture the exception (`with self.assertRaises(ValueError) as ctx:`) and check `str(ctx.exception)`.

**Run:**

```bash
cd Part2_UnitTests/Exercise3_SafeDivide
python -m unittest -v
# or: python test_divide.py
```

**Links:** https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertAlmostEqual | https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertRaises | https://docs.python.org/3/library/unittest.html#unittest-test-discovery

---

## ⭐ Part 3 — Optional Bonus Exercises

> Folder: `Part3_Optional/`  
> Both exercises below are **optional** — try them if you finish Parts 1 and 2 early or want extra practice.

---

### ⭐ Optional Exercise 1 — Exceptions: Input Validation in a Range (`Part3_Optional/Exceptions_Ex4/4_int.py`)

**Task:**  
Write a function `read_input(prompt, low, high)` that repeatedly asks the user for input until they enter a valid integer between `low` and `high` (inclusive). Print an error message for non-integers and out-of-range numbers, and always print `"Attempt processed."` in a `finally` block on every attempt.

**Sample interaction:**

```text
Please type in a number: seven
You must type a valid integer!
Attempt processed.
Please type in a number: -3
The number must be between 5 and 10.
Attempt processed.
Please type in a number: 8
Attempt processed.
You typed in: 8
```

**Hints:**

1. Define `read_input(prompt, low, high)` with a `while True:` loop inside.
2. Inside `try`, read the user's input using `input(prompt)` and convert it to `int`.
3. Check if the number is outside the allowed bounds (`value < low or value > high`): if so, print `f"The number must be between {low} and {high}."` and `continue` to the next attempt.
4. Add `except ValueError:` to print `"You must type a valid integer!"`.
5. When the number is valid and in range (e.g. in `else` or after the range check), `return` it to exit both the loop and the function.
6. Add `finally: print("Attempt processed.")` — remember that `finally` still runs right before `return`!

**Links:** https://www.w3schools.com/python/python_while_loops.asp | https://www.w3schools.com/python/python_try_except.asp | https://docs.python.org/3/tutorial/errors.html#defining-clean-up-actions

---

### ⭐ Optional Exercise 2 — Unit Tests: `grade_student(score)` — AI-Assisted Allowed (`Part3_Optional/UnitTests_Ex4_Grading/`)

- **Module (provided):** `grading.py` (`grade_student(score)`)
- **Tests (your work):** `test_grading.py`

> **🤖 AI Assistance Allowed:**  
> `grade_student(score)` uses the same `0–100` letter-grade scale from your previous Grade Calculator homework (`90–100 → "A"`, `80–89 → "B"`, `70–79 → "C"`, `60–69 → "D"`, `0–59 → "F"`, raising `ValueError` outside `0–100`).  
> For this optional exercise, **you may use an AI assistant** to help draft or expand your unit tests in `test_grading.py` — **as long as** you run the test suite yourself, review every generated assertion, verify that all required cases below are covered, and understand what each test checks.

**Task:**  
Write unit tests inside `TestGradeStudent` covering:

- **Typical values:** `95 → "A"`, `85 → "B"`, `75 → "C"`, `65 → "D"`, `30 → "F"`
- **Boundary values:** `90 → "A"`, `89 → "B"`, `80 → "B"`, `79 → "C"`, `70 → "C"`, `69 → "D"`, `60 → "D"`, `59 → "F"` (plus `0 → "F"` and `100 → "A"` if you want full endpoints)
- **Invalid values:** `score < 0` (e.g. `-1`) and `score > 100` (e.g. `101`) raising `ValueError`

**Hints:**

1. Use `self.assertEqual(grade_student(score), expected_letter)` for typical and boundary scores.
2. Use `with self.assertRaises(ValueError):` separately for a negative score (`-1`) and a score above 100 (`101`).
3. Optional: instead of repeating many single assertions, you can loop over `(score, expected)` pairs using `with self.subTest(score=score):` so every failing case is reported individually.

**Run:**

```bash
cd Part3_Optional/UnitTests_Ex4_Grading
python -m unittest -v
# or: python test_grading.py
```

**Links:** https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertEqual | https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertRaises | https://docs.python.org/3/library/unittest.html#unittest.TestCase.subTest | https://www.geeksforgeeks.org/python/unit-testing-python-unittest/

---

## 🎯 Final Notes

- Focus on **Part 1** and **Part 2** first so you complete all 6 core exercises during class.
- Run every script in `Part1_Exceptions/` with both valid and invalid inputs (text, `0`, negative numbers).
- Run `python -m unittest -v` inside each exercise folder in `Part2_UnitTests/` and verify all your tests pass (`OK`).
- If you have extra time, tackle **Part 3** — including trying AI-assisted test generation responsibly on `test_grading.py`.
