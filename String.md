## Index
- [casecmp](#casecmp-str-str)
- [cat](#cat-list)
- [chomp](#chomp-str)
- [chop](#chop-str)
- [chr](#chr-num)
- [cmp](#cmp-str-str)
- [find](#find-re-or-str-str)
- [gsub](#gsub-re-fn-str)
- [join](#join-sep-list)
- [len](#len-str)
- [match](#match-re-str)
- [ord](#ord-char)
- [rev_split](#rev_split-re-str)
- [split](#split-re-str)
- [sub](#sub-str-range)
- [to_lower](#to_lower-str)
- [to_number](#to_number-string)
- [to_symbol](#to_symbol-string)
- [to_upper](#to_upper-str)

---
#### `casecmp <str> <str>`

---
#### `cat <list>`
Concatenate *list* of strings.
```
cat ["a", "b", "c"] --> "abc" 
cat ["str"] --> "str" 
cat [] --> "" 
```
Exceptions: `Type_error`, `Invalid_argument`

---
#### `chomp <str>`

---
#### `chop <str>`

---
#### `chr <num>`
Return character defined by the code of *num*.
```
chr 0x61 --> "a" 
```
Exceptions: `Type_error`, `Invalid_argument`

---
#### `cmp <str> <str>`

---
#### `find <re-or-str> <str>`

---
#### `gsub <re> <fn> <str>`

---
#### `join <sep> <list>`
Concatenate *list* of strings inserting *sep* in between.
```
join " " ["Hello", "World"] --> "Hello World" 
join "_" ["str"] --> "str" 
join "_" [] --> "" 
```
Exceptions: `Type_error`, `Invalid_argument`

---
#### `len <str>`
Return string length.
```
len "abc" --> 3 
len "abc\x00abc" --> 7 
```
Exceptions: `Type_error`

---
#### `match <re> <str>`
Get a list of matches. Return [false](#booleans) if match failed.
```
match \[^^]\K(\w+)\s+(\w)/ "a bu c" --> ["bu c", "bu", "c"]
```
Exceptions: `Type_error`, `Regexp_error`

---
#### `ord <char>`
Return character code.
```
ord "a" --> 97 (0x61) 
```
Exceptions: `Type_error`, `Invalid_argument`

---
#### `rev_split <re> <str>`
Same as `split` but the order of substring is reversed.
Exceptions: `Type_error`, `Invalid_argument`, `Regexp_error`

---
#### `split <re> <str>`
Split string at positions where regexp matches. A matched pattern is excluded from
the string. Return a list of substrings.
```
split \\s+/ "asd asdf asdf " --> ["asd", "asdf", "asdf", ""]
```
Exceptions: `Type_error`, `Invalid_argument`, `Regexp_error`

---
#### `sub <str> <range>`
#### `sub <str> <offs> <len>`

---
#### `to_lower <str>`
Return string with all characters taken from *str* but set in lower case.
```
to_lower "foo_Bar-bazZZ" --> foo_bar-bazzz 
```
Exceptions: `Type_error`

---
#### `to_number <string>`

---
#### `to_symbol <string>`

---
#### `to_upper <str>`
Return string with all characters taken from *str* but set in upper case.
```
to_upper "foo_Bar-bazZZ" --> FOO_BAR-BAZZZ 
```
Exceptions: `Type_error`