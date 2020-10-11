# [Booleans](#booleans)
Guess what!
Ether have 2 objects of this type, namely:
* `true`, and
* `false`

Note, unlike in many common programming languages, all conditional expressions
test exactly on being *"not false"*, rather than *"not false or non-null"*.

These are singleton objects, thus you can use comparison on physical equality
for these. Also you can use `true` and `false` in patterns.
```
not true is false;
not false is true;

let (true, false) = (true, false) in
...
```



# [Numbers](#numbers)
By default numbers are internally represented with `long double` type in C.
Also, one can compile Ether to use other C types.
Being `long double` on my PC means to have 80-bit representation with 64 significand bits.
So you can also feel free to use it inplace of `ssize_t` in C.

* > Although the x86 architecture, and specifically the x87 floating-point instructions on x86, supports 80-bit extended-precision operations, ...
* > A 64-bit significand provides sufficient precision to avoid loss of precision when the results are converted back to double precision format in the vast number of cases.

See more on [wiki](https://en.wikipedia.org/wiki/Extended_precision), and don't bother about performance.



# [Strings](#strings)
Strings are implemented similar to `std::string` in C++:
- compatible with C strings (terminating null-byte)
- however, length is stored excplicitly, thus
- string can contain null-bytes

Most utilities to work with strings are contained in the [String-module](https://github.com/pidhii/ether/wiki/String).



# Symbols



# Nil



# Pairs and cons-lists



# [Regular expressions](#regular-expressions)
Regular expressions are using PCRE as backend, so refer to the PCRE documentation for the syntax of patterns.

## Syntax for regular expressions
`\<regexp>/[imsx]`
where
* **i** - caseless
* **m** - multiline mode
* **s** - '.' will match newline too
* **x** - extended mode



# Ranges



# Tuples



# Records



# Variants



# Functions
