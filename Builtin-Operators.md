## Arithmetic operators
Operator | Description | Exceptions
---------|-------------|-----------
`<x> + <y>` | Addition. | `Type_error`
`<x> - <y>` | Substraction. | `Type_error`
`<x> * <y>` | Multiplication. | `Type_error`
`<x> / <y>` | Float division. | `Type_error`
`<x> ^ <y>` | Raise *x* to the power of *y*. | `Type_error`

## Bitwize (logical) operators
Operator | Description | Exceptions
---------|-------------|-----------
`<x> land <y>` | Logical AND. | `Type_error`
`<x> lor <y>` | Logical OR. | `Type_error`
`<x> lxor <y>` | Logical XOR. | `Type_error`
`<x> lshl <y>` | Logical left shift. | `Type_error`
`<x> lshr <y>` | Logical right shift. | `Type_error`
`<x> ashl <y>` | Arithmetic left shift. | `Type_error`
`<x> ashr <y>` | Arithmetic right shift. | `Type_error`
`lnot <x>` | Logical negation. | `Type_error`

## Comparison operators
Operator | Description | Exceptions
---------|-------------|-----------
`<x> < <y>` | Less than. | `Type_error`
`<x> > <y>` | Greater than. | `Type_error`
`<x> <= <y>` | Less or equal. | `Type_error`
`<x> >= <y>` | Greater or equal. | `Type_error`
`<x> == <y>` | Equality. | `Type_error`
`<x> /= <y>` | Inequality. | `Type_error`

## Strings and regular expressions
Operator | Description | Exceptions
---------|-------------|-----------
`<string> =~ <regexp>` | Check if string matches regexp. | `Type_error`, `Regexp_error`
`<string> ++ <string>` | String concatenation | `Type_error`

## Miscellanious
Operator | Description
---------|------------
`<function> $ <expr>` | Function application operator as in Haskell
`<expr> \|> <function>` | Function application operator as in OCaml
