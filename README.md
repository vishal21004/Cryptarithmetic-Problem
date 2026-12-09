# ExpNo 8: Solve Cryptarithmetic Problem, a CSP (Constraint Satisfaction Problem) Using Python

## Aim
To solve a Cryptarithmetic Problem, a Constraint Satisfaction Problem (CSP), using Python.

## Procedure

### Input and Output

**Input:**

The algorithm takes three words as input, representing an addition problem.

```text
  B A S E
+ B A L L
---------
G A M E S
```

**Output:**

It displays the digit assigned to each letter (0–9).

For this example:

```text
  B A S E                    2 4 6 1
+ B A L L                  + 2 4 5 5
---------                  ---------
G A M E S                    0 4 9 1 6
```

## Algorithm

For this problem, we define a mapping that stores each letter and its corresponding digit.

**isValid(nodeList, count, word1, word2, word3)**

**Input:** A list of letter-digit assignments, the number of unique letters, and three words.

**Output:** True if the numerical value of word1 plus word2 equals the numerical value of word3.

**Begin**

1. Initialize `val1`, `val2`, and `val3` to zero.
2. Set `m = 1`.
3. For each letter from right to left in `word1`:
   - Find its corresponding digit in the node list.
   - Add the digit multiplied by `m` to `val1`.
   - Multiply `m` by 10.
4. Repeat the same process for `word2` to calculate `val2`.
5. Repeat the same process for `word3` to calculate `val3`.
6. Check whether `val1 + val2 = val3`.
7. If the condition is true, return True.
8. Otherwise, return False.

**End**

## Python Program

```python
from itertools import permutations

word1 = input("Enter the first word: ").strip().upper()
word2 = input("Enter the second word: ").strip().upper()
word3 = input("Enter the result word: ").strip().upper()

if not all(word.isalpha() for word in [word1, word2, word3]):
    print("Please enter valid words containing only letters.")

else:
    letters = sorted(set(word1 + word2 + word3))
    leading_letters = {word1[0], word2[0], word3[0]}

    if len(letters) > 10:
        print("No solution possible: More than 10 unique letters.")

    else:
        found = False

        for digits in permutations(range(10), len(letters)):
            mapping = dict(zip(letters, digits))

            if any(mapping[ch] == 0 for ch in leading_letters):
                continue

            val1 = int(''.join(str(mapping[ch]) for ch in word1))
            val2 = int(''.join(str(mapping[ch]) for ch in word2))
            val3 = int(''.join(str(mapping[ch]) for ch in word3))

            if val1 + val2 == val3:
                print("\nSolution Found:")
                for ch in letters:
                    print(ch, "=", mapping[ch])

                print("\n", val1, "+", val2, "=", val3)
                found = True
                break

        if not found:
            print("No solution exists.")
```

## Sample Input and Output

**Input:**

```text
Enter the first word: SEND
Enter the second word: MORE
Enter the result word: MONEY
```

**Output:**

```text
Solution Found:
D = 7
E = 5
M = 1
N = 6
O = 0
R = 8
S = 9
Y = 2

 9567 + 1085 = 10652
```

## Your Input

![alt text](<Screenshot 2026-12-03 110959.png>)

## Your Output

![alt text](<Screenshot 2026-12-03 111015.png>)

## Result

Thus, a Cryptarithmetic Problem was solved successfully using Python.
