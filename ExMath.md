# What is this module?

`ExMath` is a Luau module, meant to extend the standard `math` library. Inspired by [math module](https://docs.python.org/3/library/math.html) in Python, which has many pre-made functions to use.

This module is meant to add more pre-made features that may fit into the `math` library.

# Author's note

Thank you for using `ExMath` module.

This module was originally made to give an opportunity to read through source code, specifically Python as its `math` module is very ingenious.

~ ExMath module made by Abby (@EternalAbby)

# Documentation

## Properties

Every properties will return the most amount of digits representable in Luau.

### .e

Returns Euler's number.

It is the following constant `2.718281828459045`.

### .tau

Returns `2 * pi`.

It is the following constant `6.283185307179586`.

### .nan

Returns `0/0`. (nan, not a number)

### golden_ratio_positive

Returns the positive solution to `(a+b)/a = a/b`.

It is the following constant `1.618033988749895`.

### golden_ratio_negative

Returns the negative solution to `(a+b)/a = a/b`.

It is the following constant `-0.6180339887498949`.

## Functions

### .binet_formula(n: number): number

Returns the result from the Binet's formula using `n` as input.

### .factorial(n: number): number

Returns `n!`. Result may be large.

This function is implemented in a naive approach. That means it is computationally expensive.

### .fibonacci(n: number): number

Returns the `n`th Fibonacci number. Result may be large.

This function is implemented in a naive approach. That means it is computationally expensive.

### .is_prime(n: number): boolean

Checks if the given number `n` is a prime number.

Optimization Note:

- All primes less than 10000 is pre-computed.
- Ignores even inputs of `n`, except `2`, because that's a prime number.
- Uses the trial division primality test to check for prime numbers.
- Only checks up to the square root of `n`.
- Does not perform `sqrt`. Instead uses the squaring approach.
- Only checks using odd numbers as modulo.

However, these are only improvements on the naive trial division approach. Better primality checks are available.

Returns a boolean to determine whether `n` is a prime number.

### .middle(left: number, right: number): number

Computes the middle point of `left` and `right` using a specialized formula.

The formula used is a specialized formula to prevent integer overflow in programming languages which does not support arbitrary large numbers. This was popularized in the `Binary Search` algorithm as a bug in the original iteration of the algorithm for many years.

Derivation of the specialized formula:

```txt
Given the conventional formula for the middle point of left and right:
mid = (left + right) / 2

Inspect `left + right` in the formula, we have the following equality:
left + right = left + right
right = left + right - left

Substitute `right` into the conventional formula:
mid = (left + right) / 2
mid = [left + (left + right - left)] / 2
mid = (2 * left + right - left) / 2
mid = left + (right - left) / 2

For Binary Search, int division (`//`) is used instead of division (`/`) as indices in arrays are whole numbers.
```

Although this formula is amazing, it is not necessarily needed in Luau. A `number` primitive type in Luau is a 64-bit IEEE 753 double precision number. That means, it can represent integers up to 2^53 exactly, and up to 2^1023 with precision loss. These numbers are absurdly large, so this function's formula would not serve its main purpose in a general use-case.

Returns the computed value.

### .percentage(count: number, total: number): number

Computes the percentage between `count` and `total`. For the ratio, please use `.ratio()` function, or divide by 100.

Returns the percentage.

### .ratio(numerator: number, denominator: number): number

Computes the ratio between `numerator` and `denominator`. For the percentage, please use `.percentage` function, or multiply by 100.

Returns the ratio.

### .stirling_approximation(n: number): number

Computes [Stirling's Approximation](https://en.wikipedia.org/wiki/Stirling%27s_approximation) for input `n`. The formula used does not include the refinements for it.

This function is asymptotically equivalent to the factorial of `n`.

Returns the computed value. Result may be large.

### .triangular_number(n: number): number

Computes the `n`th [triangular number](https://en.wikipedia.org/wiki/Triangular_number). This function uses the formula for it.

The `n`th triangular number is the sum from 1 to `n`. Starting from the 0th triangular number, which is 0.

Returns the computed value.
