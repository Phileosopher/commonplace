
# The Python programming language

A high-level language. It's universally accepted, and dominates all across the world. Like [BASIC](cs-langs-specific-basic.md) once was, it's great for beginners to learn, but comes with drawbacks that beginners won't really care about.

The philosophy behind Python is to create something elegant, simple and clear. For that reason, the language is very readable and simple to understand.

Python can be *either* interpreted or compiled, which is part of its versatility.

Beyond simpler things like [web development](cs-software-webdev.md) it's very, very powerful, and the language of choice for heavy-math implementations like [machine learning](cs-ai-ml.md).

One key detail about Python is that it is relatively sparse on the punctuation, but it *does* require indentation.

## Features

Compared to many other languages, Python is very math-friendly, and there are more mathematical operations available than many other languages.

One convenient feature within Python is the formatted string literal, or f-string. It allows a convenient syntax to interpolate strings from various other [data types](data.md):

- fstring = f'This represents {number} examples of the concept for {name} to understand.'
- fstring = f'This {specific_number:.3f} always presents 3 decimal points even if the number is an integer.'

A tiny detail worth noting is that Python's interpreter reads from right to left, so the code executes in that order. Mostly:

- Mathematical calculations use [standard arithmetic operations](math-arithmetic.md), from left to right.
- Also, when a function has any default parameters, Python requires them to be specified at the end of the function call, *after* all the required parameters.

Not all function parameters are necessary, and optional arguments have a pre-existing value specified with them (e.g., x=None).

- To make the arguments optional, add "*" to its beginning (e.g., "*args") and place it as the last argument in the function.
- To make the arguments optional and also map them to a keyword (i.e., a [dictionary data structure](data-structures.md)), add "**" to its beginning (e.g., "**kwargs") and place it as the last argument in the function.

You can use the "_" indicator inside numbers as a type of thousands separator. It makes large numbers much easier to read.

[Data types](data.md) are implicitly typed, and then they are implicitly adapted as well. This is convenient, until you want a specific data type, and then you'll have to make sure you're clarifying what type of data you want it to express as.

- In practice, this basically means that most integers become floats if you operate on them long enough.

One specific form of syntactic sugar for Python is comprehensions for lists, sets, and dictionaries.

- Essentially, most programming would require three separate lines:
  1. initialize a data structure as a variable (e.g., x = list())
  2. for (item) in (iterable range with condition as an argument)
  3. (expression to use)
- Instead, comprehensions stick it all in one line:
  - variable = [(expression) for (item) in (iterable range with condition as an argument) if (optional expression) else (optional expression)]
- Further, there are shortcuts for *nested* comprehensions.
- While it may seem counterintuitive, comprehensions are actually a little bit faster to execute. The tradeoff is that they can become incredibly hard to read.

## Scaling

For all its benefits, Python doesn't scale well:

- The packaging is bad when there are lots of cross-cutting dependencies.
- There's no concurrency designed into the language.
- The code ends up becoming heavily typed, since it's not the dominant form of expression in the language.

This is barely noticeable in a small project, but becomes incredibly painful in a [large production system](cs-distsys-enterprise.md). People working on small projects love it, but not the ones who have to manage millions of lines of code.

In practice, Python is great for [creating an MVP](entrepreneur-4_freelancing.md) as fast as possible, but bogs down and traps developers later.

- However, since most [entrepreneurship](entrepreneur-1_what.md) is built by impatient people, nobody really cares about [long-term technical debt](cs-habits.md) until it's too late.
