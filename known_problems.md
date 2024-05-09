# The `known_problems` Submodule

This module is design to incorporate all the usual problems that when arise you know, sometime in the past, you solved them but, like the last time you forgot how to solve it and know you need to go back to the same StackOverflow post for the solution.

# Usage

The methods provided by the `KnownProblems` class are:

- `mcd`
- `mcm`
- `count_integer_digits`
- `count_decimal_digits`
- `sieve_of_eratosthenes`
- `sieve_of_atkin`

The names of the methods are already self explanatory plus, they provided extensive documentation, but let's see some examples.

If you want to calculate the *mcd* between some numbers, you can simply do:

```python
print(kibo.KnownProblems.mcd([15, 18]))
```

The above will print *90*.

Other cool methods are the `sieve_of_eratosthenes` and the `sieve_of_atkin` (more can be found [here for Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes) and [here for Atkin](https://en.wikipedia.org/wiki/Sieve_of_Atkin)). They're simple, Atkin not so much, and fast algorithm for finding prime numbers. \
The first one is pretty simple but the greater the limit number is the slower it gets, the second one builds on the concept of the first and while it increases a bit in complexity it also tremendously increase in speed.

Both methods will return a list of integers so, this code:

```python
print(kibo.KnownProblems.sieve_of_atkin(100))
```

will print the list `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]`.