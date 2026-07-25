# Mathematical Puzzle Collection

This repository contains a collection of interesting mathematical puzzles along with their solutions or key observations.

---

# Puzzle 1: Self-Referential Digit Count

## Problem

Fill in the blanks so that the following sentence becomes true.

> There are _ 0's, _ 1's, _ 2's, _ 3's, _ 4's, _ 5's, _ 6's, _ 7's, _ 8's, _ 9's in this sentence.

## Answer

| Digit | Count |
|-------:|------:|
| 0 | 1 |
| 1 | 11 |
| 2 | 2 |
| 3 | 1 |
| 4 | 1 |
| 5 | 1 |
| 6 | 1 |
| 7 | 1 |
| 8 | 1 |
| 9 | 1 |

### Observation

A simple trial-and-error approach eventually converges to the correct solution.

---

# Puzzle 2: Egyptian Fraction

## Problem

Find integers **a, b, c, d** such that

    1/5 = 1/a + 1/b + 1/c + 1/d

where **a, b, c, d** are integers.

## One Solution

    1/5 = 1/6 + 1/31 + 1/931 + 1/865830

Therefore,

- a = 6
- b = 31
- c = 931
- d = 865830

---

# Puzzle 3: Curious Fraction Cancellation

## Problem

Consider the fraction

    26/65

Simplifying normally gives

    26/65 = 2/5

Interestingly, removing the digit **6** from both numerator and denominator also gives

    2/5

How can we prove that this digit cancellation is generally invalid?

## Answer

Suppose

    (10a + b)/(10b + c) = a/c

Then the digit cancellation is valid **only if**

    b = (9ac)/(10a - c)

Therefore, only fractions satisfying this condition can be simplified by cancelling the common digit.

So,

    26/65

works only because it satisfies the above equation—it is not a general rule.

---

# Puzzle 4: Sum of Squares

## Problem

We know

    1 + 2 + 3 + ... + n = n(n + 1)/2

Using this result, derive a formula for

    1² + 2² + 3² + ... + n²

## Hint

Since

    Σi

is represented by a quadratic polynomial,

the sum of squares should be represented by a cubic polynomial.

Assume

    f(n) = an³ + bn² + cn + d

Determine the constants by substituting small values of **n**.

## Final Formula

    1² + 2² + ... + n² = n(n + 1)(2n + 1)/6

---

---

# Puzzle 5: Self-Describing Number

## Problem

What is special about the number

    6,210,001,000

## Answer

The number **6,210,001,000** is a **self-describing number**.

Each digit describes how many times its position appears as a digit in the entire number.

| Position | Digit | Meaning |
|---------:|------:|---------|
| 0 | 6 | There are **6 zeros** in the number. |
| 1 | 2 | There are **2 ones** in the number. |
| 2 | 1 | There is **1 two** in the number. |
| 3 | 0 | There are **0 threes** in the number. |
| 4 | 0 | There are **0 fours** in the number. |
| 5 | 0 | There are **0 fives** in the number. |
| 6 | 1 | There is **1 six** in the number. |
| 7 | 0 | There are **0 sevens** in the number. |
| 8 | 0 | There are **0 eights** in the number. |
| 9 | 0 | There are **0 nines** in the number. |

---

## Other Self-Describing Numbers

| Number of Digits | Self-Describing Number |
|-----------------:|------------------------|
| 10 | 6210001000 |
| 9 | 521001000 |
| 8 | 42101000 |
| 7 | 3211000 |
| 6 | No such number |
| 5 | 21200 |
| 4 | 1210 |
| 3 | No such number |
| 2 | No such number |

### Pattern

Starting from the 10-digit number:

    6210001000

- 9-digit number: Reduce the leading **6** to **5** and remove one zero.
- 8-digit number: Continue the same pattern.
- 7-digit number: Continue the same pattern.
- 6-digit number: No such number exists.
- 5-digit number: 21200
- 4-digit number: 1210

---

# Puzzle 6: Automorphic Numbers

## Problem

What is special about the following numbers and their squares?

## Answer

These numbers are called **Automorphic Numbers**.

An automorphic number is a number whose square ends with the number itself.

| Number | Square | Observation |
|-------:|-------:|-------------|
| 1 | 1 | Ends with 1 |
| 5 | 25 | Ends with 5 |
| 6 | 36 | Ends with 6 |
| 25 | 625 | Ends with 25 |
| 76 | 5776 | Ends with 76 |

### Examples

    5² = 25
        ↑
      Ends with 5

    6² = 36
        ↑
      Ends with 6

    25² = 625
         ↑↑
      Ends with 25

    76² = 5776
          ↑↑
       Ends with 76

These are the only automorphic numbers between **1 and 100**.
---
---

# Puzzle 7: SEND + MORE = MONEY

## Problem

Replace each letter with a unique digit (0–9) so that the addition is correct.

```text
    S E N D
+   M O R E
------------
  M O N E Y
```

Each letter represents a different digit, and no number can begin with **0**.

---

## How to Find the Solution

Instead of trying every possibility, use the rules of addition.

### Step 1: Determine **M**

The sum of two 4-digit numbers produces a 5-digit number.

Therefore, the leftmost digit **M** must be

```text
M = 1
```

---

### Step 2: Determine **O**

Consider the thousands column.

```text
S + M + carry = O
```

Since **M = 1** and there is a carry into the fifth digit,

```text
S + 1 ≥ 10
```

The carry leaves

```text
O = 0
```

---

### Step 3: Determine **S**

Since

```text
S + 1 ≥ 10
```

the only remaining digit that satisfies this is

```text
S = 9
```

---

### Step 4: Work from Right to Left

Now solve each column.

Units column:

```text
D + E = Y + 10 × carry
```

Tens column:

```text
N + R + carry = E + 10 × carry
```

Hundreds column:

```text
E + O + carry = N
```

Since

```text
O = 0
```

this becomes

```text
E + carry = N
```

Using the remaining unused digits and satisfying every column uniquely gives

```text
N = 6
E = 5
D = 7
R = 8
Y = 2
```

---

## Final Answer

| Letter | Digit |
|--------|------:|
| S | 9 |
| E | 5 |
| N | 6 |
| D | 7 |
| M | 1 |
| O | 0 |
| R | 8 |
| Y | 2 |

---

## Verification

```text
    9567
+   1085
------------
   10652
```

```text
9567 + 1085 = 10652
```

Therefore,

```text
SEND = 9567
MORE = 1085
MONEY = 10652
```
# Puzzle 8 :
<img width="686" height="386" alt="puzzle" src="https://github.com/user-attachments/assets/e99c76eb-f555-4436-9345-d2b204e26a5c" />
