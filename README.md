# Day-49-Collatz-Conjecture

Day 49/100 - Python Program to Test Collatz Conjecture for a Given Number

# Test Collatz Conjecture

A program to generate and display the sequence of numbers for a given integer according to the famous Collatz conjecture (also known as the $3n + 1$ problem).

## 📝 Description

This program explores an unsolved mathematical problem: the **Collatz Conjecture**. The conjecture states that no matter what positive integer you start with, following a specific set of rules will always eventually lead you to the number 1.

The script utilizes a `while` loop that continues to execute as long as the current number is not equal to 1 (`while n != 1`). Inside the loop, it applies the two mathematical rules of the conjecture:

1. If the number is even (`n % 2 == 0`), divide it by 2 using integer division (`n // 2`).
2. If the number is odd, multiply it by 3 and add 1 (`3 * n + 1`).

Additionally, the program implements robust error handling. It uses a `try-except` block to catch a `ValueError` if the user attempts to input non-numerical characters (like letters or symbols), preventing the application from crashing.

---

## 🎯 Problem Statement

### Input:

* **Input 1:** A single positive integer inputted by the user via the terminal.

### Output:

* A prefix stating: "Starting number: [n]"
* The sequence of calculated numbers separated by spaces on a single line.
* A suffix stating: "Reached 1!"
* If the input is invalid or negative, an appropriate error message is displayed.

### Rules:

1. The program must accept input from the user and attempt to cast it to an integer.
2. The program must use a `try-except` block to catch any `ValueError` during the input phase.
3. The program must evaluate if the inputted integer is strictly greater than 0. If not, it must prompt the user for a positive integer and terminate.
4. The program must use a loop to apply the $n / 2$ rule for even numbers and the $3n + 1$ rule for odd numbers until the number reaches $1$.
5. The sequence must be printed dynamically using the `end=" "` parameter in the print function.

---

## 💡 Examples

### Example 1 (Standard Even Start)

**Input:**

```
6

```

**Output:**

```
Starting number: 6
3 10 5 16 8 4 2 1 
Reached 1!

```

**Explanation:** * 6 is even $\rightarrow 6 / 2 = 3$

* 3 is odd $\rightarrow (3 \times 3) + 1 = 10$
* 10 is even $\rightarrow 10 / 2 = 5$
* 5 is odd $\rightarrow (5 \times 3) + 1 = 16$
* 16 is even $\rightarrow 16 / 2 = 8$
* (Sequence continues: 4, 2, 1). The loop successfully terminates.

### Example 2 (Standard Odd Start)

**Input:**

```
5

```

**Output:**

```
Starting number: 5
16 8 4 2 1 
Reached 1!

```

**Explanation:** The number 5 immediately triggers the odd rule ($3 \times 5 + 1 = 16$), plunging it straight into the descending powers of two ($16 \rightarrow 8 \rightarrow 4 \rightarrow 2 \rightarrow 1$).

### Example 3 (Negative Number Handling)

**Input:**

```
-10

```

**Output:**

```
Please enter a positive integer.

```

**Explanation:** The function intercepts the negative number at the initial `if n <= 0:` check, printing a safe error message to avoid an infinite loop or unexpected mathematical behavior.

### Example 4 (String Input Handling)

**Input:**

```
hello

```

**Output:**

```
Invalid input! Please enter a valid integer.

```

**Explanation:** The `int()` cast fails, raising a `ValueError`. The `except ValueError:` block catches this exception and prints a user-friendly error message without breaking the script.

---

## 🚀 How to Use

1. **Clone this repository** (or save the script)

```bash
git clone https://github.com/adiaryaz/Day-49-Collatz-Conjecture.git
cd collatz-conjecture

```

2. **Run the program**:

```bash
python main.py

```

Enter a positive integer when prompted to test it against the Collatz conjecture and observe its path down to 1.
