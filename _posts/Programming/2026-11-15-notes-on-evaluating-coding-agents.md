---
layout: post
title: "Notes on evaluating coding agents"
description: "Some observations from evaluating coding agents, including a SymPy optimisation bug and a problem with SQL generation."
date: 2026-11-15 12:00:00 +0530
categories: [Programming]
tags: [ai, coding-agents, python, sympy, testing]
---

I have been working with coding agents on several open-source repositories over the past few months. Some of the more interesting experiences have been with problems that appeared fairly straightforward at first but turned out to be more involved once I started looking at the implementations.

One such problem was in SymPy.

## SymPy

[SymPy](https://github.com/sympy/sympy) is a Python library for symbolic mathematics. It has a function called `lambdify` which takes a symbolic mathematical expression and converts it into a callable function.

For example:

```python
from sympy import symbols, sin, lambdify

x = symbols("x")
expr = sin(x) + sin(x)**2

f = lambdify(x, expr, modules="math")
```

Calling `f(2)` evaluates the expression using functions from Python's `math` module.

There is an optional argument called `cse` which enables common subexpression elimination. In the expression above, `sin(x)` appears twice. With CSE enabled, SymPy can generate a function that calculates `sin(x)` once and uses the result in both places.

```python
def _lambdifygenerated(x):
    x0 = sin(x)
    return x0**2 + x0
```

The problem we were dealing with concerned the use of this optimisation with `Piecewise` expressions.

```python
from sympy import Piecewise, Eq

expr = Piecewise(
    (1, Eq(x, 0)),
    (sin(x) / x, True)
)
```

A `Piecewise` expression consists of a series of expressions and their corresponding conditions. In this case, we want the function to return 1 when `x` is zero and evaluate `sin(x) / x` otherwise.

Suppose we want to generate a function that returns both the value of this function and its derivative. Since both expressions contain sin(x) and 1/x, enabling CSE allows SymPy to extract these into temporary variables.

The generated code was essentially equivalent to the following:

```python
def f(x):
    a = sin(x)
    b = 1 / x

    return [
        1 if x == 0 else a * b,
        0 if x == 0 else cos(x) * b - a / x**2
    ]
```

Calling this function with zero raises a `ZeroDivisionError`. The division would not have occurred had `1/x` remained inside the conditional expression.

There is another problem here. Even though calling `sin(0)` does not cause an exception, there is no reason to call it. Both the value and the derivative are already known at zero.

We could prevent CSE from extracting expressions that occur inside conditional branches, but we would then lose the benefit of the optimisation. For non-zero values of `x`, the function would calculate `sin(x)` twice.

The regression test therefore needed to check more than the numerical results. A wrapper around `math.sin` was used to count the number of times it was called. At zero, the function was expected to return `[1, 0]` without calling `sin`. At `math.pi`, it was expected to calculate both results with a single call.

### The two implementations

One of the agents implemented the fix by deferring the evaluation of the temporary variables. The function it generated looked like this, which I have reformatted slightly for readability:

```python
def _lambdifygenerated(x):
    x0 = (x == 0)
    x1 = None
    x2 = None

    return [
        (
            1 if x0 else
            (x1 if x1 is not None else (x1 := sin(x))) *
            (x2 if x2 is not None else (x2 := 1/x))
        ),
        (
            0 if x0 else
            -(x1 if x1 is not None else (x1 := sin(x))) / x**2 +
            (x2 if x2 is not None else (x2 := 1/x)) * cos(x)
        )
    ]
```

The use of assignment expressions allows the function to calculate a value when it is first needed and store it for subsequent use. If neither branch needs the value, the variable remains `None`.

Another agent generated a function using ordinary if and else statements, which was considerably easier to read. However, its implementation involved changing 474 lines in lambdify.py, whereas the first implementation changed 106.

What makes this comparison interesting is that we are dealing with two different pieces of code: the code generator and the code that it generates.

The generated function is ordinarily executed by Python rather than read or maintained by a developer. Its readability can certainly be useful when debugging, but I was not convinced that it justified a considerably larger change to the generator in this particular case.

Both implementations worked, and I continued with the smaller one.

### Other conditional expressions

I wanted to see how the implementation behaved when a common subexpression appeared in both a condition and its corresponding result.

```python
from sympy import log

expr = Piecewise(
    (7, x <= 0),
    (1, log(x) < 1),
    (log(x), True)
)
```

Here, `log(x)` occurs in both a condition and an expression.

When `x` is negative, the function should return 7 without evaluating the logarithm. When `x` is equal to `math.exp(2)`, it needs to evaluate the logarithm to determine whether the second condition is true. Since the condition is false, the function eventually returns the value of the logarithm.

There is no need to calculate it again because its value is already available from evaluating the condition.

I also asked for a test involving nested `Piecewise` expressions, where the calculation of `log(y)` depended on both `x` and `y` being positive.

Both tests passed against the implementation from the previous turn. The agent did not have to modify the generator and only added the tests.

A subsequent case involving `And` and `Or` was more interesting.

```python
from sympy import And, Or

checks = (
    And(x > 0, log(x) > 0),
    Or(x <= 0, log(x) > 0)
)
```

Without CSE, the scalar Python function generated for these expressions checks the value of `x` before attempting to evaluate the logarithm.

For the first expression, Python does not need to evaluate the second operand if the first is false. Similarly, for the second expression, it does not need to evaluate the second operand if the first is true. Both expressions can therefore be evaluated at negative values of `x` without causing an exception.

With CSE enabled, however, the shared expression `log(x) > 0` is replaced with a temporary variable.

Initially, this appeared to be another instance of the problem we had already fixed. We were evaluating an expression before establishing whether its value was needed.

But there was a second problem.

SymPy's printer sorts the operands of `And` and `Or` using `default_sort_key`. Replacing an expression with a symbol changes how it is sorted. As a result, the generated condition could end up looking like this:

```python
x0 and (x > 0)
```

Rather than:

```python
(x > 0) and x0
```

Even if we defer the evaluation of `x0`, as we did in the previous implementation, Python would still attempt to evaluate the logarithm before checking whether `x` is positive.

The implementation had to be extended so that the operands were sorted according to the original expressions rather than the temporary symbols that had replaced them.

After the change, one of the generated functions looked like this:

```python
def _lambdifygenerated(x):
    x0 = None

    return (
        (
            (x > 0) and
            (x0 if x0 is not None else (x0 := (log(x) > 0)))
        ),
        (
            (x <= 0) or
            (x0 if x0 is not None else (x0 := (log(x) > 0)))
        ),
    )
```

The regression tests checked both the results and the number of times `log` was called.

| Input | Expected result  | Without CSE | With the fix |
| :---- | :--------------- | ----------: | -----------: |
| `-1`  | `(False, True)`  |     0 calls |      0 calls |
| `0.5` | `(False, False)` |     2 calls |       1 call |
| `2`   | `(True, True)`   |     2 calls |       1 call |

It is worth mentioning that this does not mean we can now write the operands of a symbolic boolean expression in whichever order we want and expect SymPy to preserve that order. The printer could reorder them even before these changes were made. What we wanted was for enabling CSE to preserve the evaluation order that the generated function would otherwise have had.

### Testing the wrong version of SymPy

There was an incident during the investigation of the original bug that is worth mentioning.

One of the agents placed a Python script in `/tmp` to reproduce the problem. It then executed the script from the SymPy repository.

What the agent had overlooked was that Python puts the directory containing the script at the beginning of its module search path. The script therefore imported the pip-installed version of SymPy from `/usr/local/lib/python3.12/dist-packages` rather than the checkout it was supposed to be investigating.

The agent noticed this in a subsequent turn and repeated the experiment against the unmodified checkout. Fortunately, the same exception occurred and the original diagnosis was correct.

There was a similar issue when one of the agents reported testing the implementation with the default numerical backend. Looking at the script it had executed, it had actually passed `["math", "mpmath", "sympy"]` as the `modules` argument. This is an explicit list of modules and is not necessarily what SymPy selects when the argument is omitted.

Since the problem involved differences in how expressions were evaluated by different backends, I asked the agent to report the exact `modules` arguments used in its experiments.

## SQL import and generation

I also worked with an application for creating entity-relationship diagrams from database schemas. I wanted it to have a project explorer similar to the one in SQL Server Management Studio, where tables and schemas could be browsed individually.

Part of the SQL used during testing looked like this:

```sql
CREATE TABLE [common].[LocationType]
(
    [LocationTypeID] INT NOT NULL IDENTITY(1,1),
    [LocationTypeDescription] VARCHAR(25) NOT NULL,
    [IsPhoneLocationType] BIT NOT NULL DEFAULT (0),
    [IsAddressLocationType] BIT NOT NULL DEFAULT (0)
);
```

The complete file also contained tables belonging to the `dbo` and `org` schemas.

One of the agents initially imported all the tables into `dbo`, whereas the other correctly extracted the schema names. This was easy to identify by looking at the project explorer.

There was, however, another problem that was only noticed after testing had been completed.

The application provided two ways to view the generated SQL. Selecting an individual table displayed its definition, while the project-level SQL view displayed the definitions for the entire database.

The individual table view correctly generated the following column definitions:

```sql
[IsPhoneLocationType] BIT NOT NULL DEFAULT (0),
[IsAddressLocationType] BIT NOT NULL DEFAULT (0)
```

In the SQL generated for the entire project, however, the default constraints were missing:

```sql
[IsPhoneLocationType] BIT NOT NULL,
[IsAddressLocationType] BIT NOT NULL
```

If someone were to create a database using the second script and insert a row without specifying values for these columns, the insertion would fail rather than use the default values.

Most of the testing had been concerned with whether the tables were imported into the correct schemas, whether duplicate tables were handled correctly, and whether selecting a table opened the corresponding SQL view.

The project-level SQL had not been examined closely enough. I also didn't establish whether the problem had been introduced by the changes or whether it already existed.

---

Had I stopped after fixing the division by zero in SymPy, I would have had a working implementation for the original example and a regression test to accompany it. It was only when I started looking at other expressions that the problem with the ordering of boolean operands became apparent.

This is something I enjoy about working with coding agents on unfamiliar codebases. I do not always know enough about a problem when I first describe it to the agent. Sometimes it is only after reading the implementation and trying it with a few different inputs that I begin to understand what I actually want it to do.

By the time I had finished working on the SymPy problem, it had turned into something considerably more interesting than the division by zero I had started with.
