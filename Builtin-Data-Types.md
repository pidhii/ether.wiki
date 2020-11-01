# Contents
- [Booleans](#booleans)
- [Numbers](#numbers)
- [Strings](#strings)
- [Symbols](#symbols)
- Nil
- Pairs and cons-lists
- Regular expressions
- Ranges
- Tuples
- Records
- Variants
- Functions

***

# [Booleans](#booleans)
Guess what!
Ether has 2 objects of this type, namely:
* `true`, and
* `false`

Note, unlike in many common typeless scripting languages, all conditional expressions
test exactly on being *"not false"*, rather than *"not false or non-null"*.

These are singleton objects, thus you can use the comparison of physical equality
for these. Also, you can use `true` and `false` in patterns.
```
not true is false;
not false is true;

let (true, false) = (true, false)
...
```

# [Numbers](#numbers)
By default numbers are internally represented with the `long double` type in C.
Also, one can compile Ether to use other C types.
Being `long double` on my computer means having an 80-bit representation with 64 significant bits.
So you can also feel free to use it in place of `ssize_t` in C.

> Although the x86 architecture, and specifically the x87 floating-point instructions on x86 support 80-bit extended-precision operations, ...

> A 64-bit significand provides sufficient precision to avoid loss of precision when the results are converted back to double precision format in a vast number of cases.

See more on [wiki](https://en.wikipedia.org/wiki/Extended_precision), and don't bother about performance.

## Syntaxis
Following examples cover supported formats:
* `1234` &mdash; "integer";
* `12.34` &mdash; float;
* `12.34E-5` &mdash; scientific notation;
* `1_234.56_78` &mdash; fill free to use underscores in any part of the number (almost);
* `0xDEAD_BEAF` &mdash; hexademical;
* `inf` and `nan`&mdash; inifinity and Not-A-Number.
Note that octal numbers are missing (I rarely use these and was yet too lazy to implement them).

Of course you can explicitly specify a sign. However be aware that due to the syntax of function application,
in some case you have to surround an expression with parentheses:
```
-1 --> ok
2 + -1 --> ok
foo a b -1 --> (foo a b) - 1
foo a b (-1) --> ok
```

## Testing NaNs and infinities
All NaN values equal under `eq`.
Sign of the NaN<sup>ness</sup> is irrelevant:
```
nan eq +nan --> true
nan eq -nan --> true
```

Infinities equal under `eq` too.
However a sign matters here:
```
inf eq +inf --> true
inf eq -inf --> false
```


# [Strings](#strings)
Strings are implemented similar to `std::string` in C++:
- compatible with C strings (terminating null-byte)
- however, the length is stored explicitly, thus
- string can contain null-bytes

String constants can be used inside patterns.

Most utilities to work with strings are contained in the [String-module](https://github.com/pidhii/ether/wiki/String). 

## Syntaxis
Syntaxis for strings splits into two classes: *strings* and *q-strings*.
*Strings* are enclosed in double-quotes or in `{<anything>|` ... `|<anything>}` (not that *anything* is must be the same in opening and closing "quotes"):
```
"string"
"string with \"double quotes\""
{hasta-la-vista|another "string"|hasta-la-vista}
```

### Normal strings
In this case, you can use usual escape sequences and [*inline expressions*](#inline-expressions) (see below).

Supported escape sequences inside *string* are:
- `"\0"` &mdash; null-byte;
- `"\a"` &mdash; [alert](https://en.wikipedia.org/wiki/Bell_character);
- `"\b"` &mdash; [backspace](https://en.wikipedia.org/wiki/Backspace);
- `"\e"` &mdash; [escape character](https://en.wikipedia.org/wiki/Escape_character);
- `"\f"` &mdash; [form feed](https://en.wikipedia.org/wiki/Page_break#Form_feed);
- `"\n"` &mdash; line break;
- `"\r"` &mdash; [carriage return](https://en.wikipedia.org/wiki/Carriage_Return);
- `"\t"` &mdash; horizontal tab;
- `"\v"` &mdash; [vertical tab](https://en.wikipedia.org/wiki/Vertical_Tab);
- `"\?"` &mdash; [i dunno](https://en.wikipedia.org/wiki/Escape_sequences_in_C#Table_of_escape_sequences), have it because it is available in C
- `"\x[0-9a-fA-F]{1,2}"` &mdash; hexademical value of a byte.
- `"\""` &mdash; double quote;
- `"\\"` &mdash; back slash;
- `"\{"` &mdash; '{', use to escape [inline-epressions](#inline-expressions)

#### Inline expressions
This is like a `$<variable>`-syntaxis in bash or wherever else.
However, in Ether any expression can be "inlined" into a string.
To do this surround the expression with `{` ... `}`:
```
let a, b = (37, 7)
"{a} + {b} = {a + b}" --> "37 + 7 = 42"
```
You can even have a string inside a string this way (but you should avoid it, ...I mean it's just not normal):
```
"foo{ "bar{ "baz" }" }" --> "foobarbaz"
```

### Q-Strings
'Q' stands for "quoted". This is similar to single-quoted strings in Python:
the only interpreted escape sequences are `'\'''`, a single quote, and `'\\'`, a back slash.
```
'this is a "q-string"' --> this is a "q-string"
'and \n will be an \'\n\'' --> and \n will be an '\n'
```

### Multiline strings
Both [strings](#normal-strings) and [q-strings](#q-strings) can span multiple lines.
A line break will turn into a line break inside resulting string.
To avoid this behaviour, line break can be escaped with a back slash.
Note that the back slash has to be the last character of the line, i.e. RIGHT BEFORE THE LINE BREAK. 
```
"first line
second line \
continuation of the second line" --> 'first line\nsecond line continuation of the second line'
```


# [Symbols](#symbols)
These are singleton objects and thus can be tested on physical equality.
As with most other types, these can be used inside patterns.

In the code, symbols begin with an upper case character.
```
This_is_a_symbol

this_is_an_identifier
```
However one can create a symbol from a string with the `String.to_symbol` function, thus,
in general, symbols admit arbitrary string representation.  

The purpose of symbols is to be a string-like constant which, in contrast to [strings](#strings) can be tested on physical equality,
and so may yield better performance in dispatches.
Another use for symbols is to be "the choice" when you need *some* constant for whatever reason.
For example, `List.filter_map` function exploits symbol `Filter_out` in the following way:
user-supplied function, `f`, is evaluated inside a `try`-syntax;
to skip an element during the iteration `f` will `raise` the `Filter_out`;
`List.filter_map` catches the exception, and if it `is` `Filter_out`, an element will be skipped, and iteration proceeds.   


# Nil


# Pairs and cons-lists


# Regular expressions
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
