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
An assignment is itself an executable statement, its right-hand side can contain an expression.