# Python Internship Tasks

My weekly tasks for the Yuva Intern Python internship.

## How to run

1. Open [Google Colab](https://colab.research.google.com).
2. Choose **File → Upload notebook** and select a `.ipynb` file.
3. Run each code cell and type the inputs when asked.

## Week 1: Python Basics

Simple programs using input, variables and conditions.

### Contents

`Week1_Python_Basics.ipynb` contains two programs:

1. **Simple calculator:** takes two numbers and an operator (`+`, `-`, `*`, `/`) and prints the answer. It shows an error for division by zero or an invalid operator.
2. **Student grade calculator:** takes marks in 5 subjects (each out of 100) and prints the total, percentage and grade.

| Percentage | Grade |
|---|---|
| 80 and above | A |
| 65 to below 80 | B |
| 50 to below 65 | C |
| 33 to below 50 | D |
| Below 33 | Fail |

### Examples

| Program | Input | Result |
|---|---|---|
| Calculator | `12`, `4`, `*` | `Answer: 48.0` |
| Calculator | `10`, `0`, `/` | `Error: Cannot divide by zero.` |
| Grades | `85, 78, 92, 74, 88` | 83.40%, grade A |
| Grades | `25, 30, 20, 35, 28` | 27.60%, grade Fail |

### Concepts used

Variables, data types, type conversion, `if`/`elif`/`else`, `for` and `while` loops.

## Week 2: Loops and Lists

Repeating work with loops and storing many values in lists.

### Contents

`Week2_Loops_and_Lists.ipynb` contains three programs:

1. **Multiplication table:** prints the table (1 to 10) of any whole number using a `for` loop.
2. **Student marks:** stores 10 names and marks in lists and prints the topper, lowest scorer, class average and number of students above average.
3. **Guess the number:** picks a random number from 1 to 100, gives "Too high" or "Too low" hints in a `while` loop and counts the tries.

### Examples

| Program | Input | Result |
|---|---|---|
| Table | `7` | `7 x 1 = 7` up to `7 x 10 = 70` |
| Student marks | none | Topper Neha (95), lowest Ravi (36), average 71.2, 6 above average |
| Guess the number | your guesses | Hints, then the number of tries |

### Concepts used

`for` and `while` loops, lists, `max`, `min`, `sum`, `len`, `index` and the `random` module.

## Reference

[Official Python tutorial: An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html)

## Author

Gurcharan Singh
