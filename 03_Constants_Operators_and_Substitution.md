# PowerMill Macro Command Reference

## 3. Language Reference

### 3.7 Constants

| Constant | Value |
|---|---|
| `PI` | `3.141593` |
| `E` | `2.718282` |
| `TRUE` | `1` |
| `FALSE` | `0` |
| `CRLF` | New line (used in message and dialog text) |

### 3.8 Operators

#### Arithmetic

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition (also string/list concatenation) | `3+5` = 8 |
| `-` | Subtraction | `5-3` = 2 |
| `*` | Multiplication | `5*3` = 15 |
| `/` | Division | `6/2` = 3 |
| `%` | Modulus (remainder) | `11%3` = 2 |
| `^` | Power | `2^3` = 8 |

#### Relational

| Symbol | Text form | Meaning |
|---|---|---|
| `==` | `EQ` | Equal to |
| `!=` | `NE` | Not equal to |
| `<` | `LT` | Less than |
| `<=` | `LE` | Less than or equal |
| `>` | `GT` | Greater than |
| `>=` | `GE` | Greater than or equal |

The result is `1` (true) or `0` (false). `=` assigns; `==` compares.

String comparisons are **case-sensitive**; use `lcase()` or `ucase()` when case must be ignored.

#### Logical

| Operator | Meaning |
|---|---|
| `AND` | True only if all operands are true |
| `OR` | True if at least one operand is true |
| `XOR` | True if exactly one operand is true |
| `NOT` | Inverts the value |

The guide's expression examples also use `&` and `|` for AND and OR.

#### Operator precedence

Highest to lowest:

| Order | Operation | Description |
|---|---|---|
| 1 | `()` | Function call / parenthesised grouping |
| 2 | `[]` | Square-bracket grouping |
| 3 | `+ - !` | Unary prefix operators |
| 4 | `cm mm um ft in th` | Unit conversion |
| 5 | `^` | Exponents and roots |
| 6 | `* / %` | Multiplication, division, modulo |
| 7 | `+ -` | Addition, subtraction |
| 8 | `< <= > >=` | Relational |
| 9 | `== !=` | Equality |
| 10 | `AND` | Logical AND |
| 11 | `NOT` | Logical NOT |
| 12 | `XOR` | Logical XOR |
| 13 | `OR` | Logical OR |
| 14 | `,` | List element separator |

Examples:

- `a * -2` means `a * (-2)`
- `!x == 0` means `(!x) == 0`
- `$a = -b + c*d - e` means `((-b)+(c*d))-e`
- `$a = b mm * c in + d` means `(((b mm)*(c in))+d)`

#### Unit conversion

Unit tokens are written **after** a value and convert that value into the project's current units. Their precedence is 4 (above `^`).

| Token | Unit |
|---|---|
| `mm` | millimetres |
| `cm` | centimetres |
| `um` | micrometres |
| `ft` | feet |
| `in` | inches |
| `th` | thou (1/1000 inch) |

```powerMILL
$a = b mm * c in + d
// equivalent to:
$a = (((b mm) * (c in)) + d)
```

### 3.9 Assigning values

When a value is assigned, the expression is evaluated immediately and only the result is stored. This is equivalent to using the `EVAL` modifier with `EDIT PAR`:

```powerMILL
EDIT PAR "Stepover" EVAL "Tool.Diameter * 0.6"
$Stepover = Tool.Diameter * 0.6
```

The `$` prefix is optional in most contexts but must be used on the left of an assignment inside a macro.

### 3.10 Substitution into commands

`${expression}` substitutes the value of an expression into a PowerMill command:

```powerMILL
EDIT BOUNDARY $name OFFSET ${-offset}
RENAME TOOLPATH $base ${NewNamePrefix + " " + base}
```

### 3.11 Comparing variables and strings

- Use `==` and `!=` for comparison.
- Relational operators apply to numbers and strings.
- String equality is case-sensitive.