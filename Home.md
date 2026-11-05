# Basic Features of the ABAP Language

- **Statements:** Instructions ending with a period (`.`). Expressions calculate values.
- **Not case-sensitive:** Keywords and variable names can use uppercase or lowercase. Is recommended to use uppercase for keywords and lowercase for identifiers.
- **Statically typed:** Each variable has a fixed type that does not change during execution.
- **Built-in database access:**
  - **SQL:** Reads and modifies database data.
  - **EML:** Reads and modifies RAP business objects.

# Statements and Expressions

- **Two types of statements shown:**
  - **Declarative:** Define variables and their types. Example: `DATA age TYPE i.` creates an integer variable.
  - **Executable:** Perform actions, such as assigning values, joining text, or reading data. `CONCATENATE` joins text values.
- **Assignments (`=`):** Evaluate the right-hand side and store its value in the variable on the left. Example: `age = age + 1.` increases `age` by one.
- **Expressions:** Produce a value that can be used within a statement.
  - **Arithmetic:** `age + 1` calculates a number.
  - **Function:** `replace( val = 'Hello World' sub = 'World' with = 'Keti' )` produces `Hello Keti`.
  - **Conditional:** `COND` chooses a value using `WHEN`, `THEN`, and `ELSE`.
- **`&&`:** Joins text without automatically adding spaces. Example: `'Hello' && ' ' && 'Keti'` produces `Hello Keti`.
- **`#`:** Lets ABAP infer a type from the surrounding context where the syntax supports it, for example in `COND #( ... )`.
- **`.`:** Ends a statement. One statement can span several lines, a line break alone does not end it.
- **Literals and variables:** `'Hello'` is literal text, `name` refers to the value stored in a variable.

## Short Example

```abap
DATA name TYPE string.
DATA text TYPE string.

name = 'Keti'.
text = 'Hello' && ' ' && name.
```

The declarations create two text variables. The assignments set `name` to `Keti` and `text` to `Hello Keti`.

# Data Objects in ABAP

A data object in an ABAP program represents a reserved section of the program memory.

ABAP knows three types of data objects: Variables, Constants, and Literals.

| Type | Meaning | Example |
|---|---|---|
| **Variable** | A named value that can change while the program runs. | `booked_seats` |
| **Constant** | A named value that stays fixed while the program runs. | `max_seats` |
| **Literal** | A value written directly in the code. | `180`, `1`, `'LH'` |

```abap
DATA booked_seats TYPE i.              " Starts at 0
CONSTANTS max_seats TYPE i VALUE 180.  " Stays at 180

booked_seats = booked_seats + 1.       " Changes from 0 to 1
```

`TYPE i` means **integer**. In the constant declaration, `max_seats` is the constant’s name and `180` is the literal that sets its value.

# Data Types in ABAP

A **data type** determines what a variable can store and its technical properties.

## Elementary Types

| Type | Purpose | Example |
|---|---|---|
| `c` | Fixed-length text | `'SAP'` |
| `string` | Variable-length text | `Hello ABAP` |
| `n` | Digit text, preserving leading zeros | `'00125'` |
| `b` | 1-byte integer, 0–255* | `100` |
| `s` | 2-byte integer, −32,768–32,767* | `1500` |
| `i` | 4-byte integer | `42` |
| `int8` | 8-byte integer | `5000000000` |
| `p` | Packed decimal number | `49.95` |
| `decfloat16` | Decimal number with 16 significant digits | `123.456` |
| `decfloat34` | Decimal number with 34 significant digits | `123.456789` |
| `f` | Binary floating-point number | `3.14159` |
| `d` | Date: `YYYYMMDD` | `'20261105'` |
| `t` | Time: `HHMMSS` | `'143000'` |
| `utclong` | UTC timestamp with date and time | Event timestamp |
| `x` | Fixed-length binary data | Hexadecimal `'FF00'` |
| `xstring` | Variable-length binary data | Image or PDF bytes |

*`b` and `s` cannot be used directly after `TYPE`; access them through Dictionary types such as the data elements `int1` and `int2`.

## Declaration Examples

```abap
DATA name       TYPE c LENGTH 20 VALUE 'Keti'.
DATA message    TYPE string VALUE `Hello ABAP`.
DATA product_id TYPE n LENGTH 5 VALUE '00125'.
DATA quantity   TYPE i VALUE 42.
DATA price      TYPE p LENGTH 8 DECIMALS 2 VALUE '49.95'.
DATA today      TYPE d VALUE '20261105'.
```

- `LENGTH`: characters for `c` and `n`; bytes for `p` and `x`.
- `DECIMALS`: digits after the decimal point for `p`.
- **The type determines the space:** `TYPE i` uses 4 bytes whether the value is `42` or `100`.
- `n` stores digit text; use numeric types for calculations.
- `f` can introduce decimal rounding differences.

## Other Types

| Type | Purpose |
|---|---|
| Structure | Groups related fields |
| Internal table | Stores multiple rows; standard, sorted, or hashed |
| Reference | Refers to data or objects: `REF TO` |
| Enumeration | Defines a set of named values |
| Mesh | Connects internal tables through associations |
| RAP derived type | Provides structures and tables for RAP operations |

`abap_bool` is a predefined character-based type used with `abap_true` and `abap_false`.

**Generic types**, such as `any`, `numeric`, and `ANY TABLE`, leave some properties unspecified and are used mainly for parameters and field symbols.