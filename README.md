```python
import operator

from typing import Callable, Any

type Structured = Any # could be anything but want to show that it is structured output
type character = str  # actually a single character string but hey

# A generic parser is a callable that takes a string and returns a tuple of (Structured parsed, remaining string)
GenericParser = Callable[[str], tuple[Structured, str]]

# A parser function takes a Structured input and returns a GenericParser
ParserF = Callable[[Structured], GenericParser]

class ParserError(Exception):
    pass
```


```python
def example_parser(s: str) -> tuple[Structured, str]:
    """A simple parser, parses the first character and returns it along with the rest of the string."""
    return s[0], s[1:]

example_parser("hello")
```




    ('h', 'ello')




```python
def parse(p: GenericParser, s: str) -> tuple[Structured, str]:
    """
    Given a generic (string -> Structured, string) parser p and a string s,
    parses s using p and returns the result.
    """
    a, s = p(s)
    return a, s

parse(example_parser, "world")
```




    ('w', 'orld')




```python
def any_char() -> GenericParser:
    """Now build a function that returns a parser which parses any single character."""
    def func(s):
        return s[0], s[1:]
    return func

parse(any_char(), "example")
```




    ('e', 'xample')




```python

def specific_char(c) -> GenericParser:
    """Now build a function that returns a parser which expects to start with a specific character c."""
    def func(s):
        if s[0] == c:
            return s[0], s[1:]
        raise ParserError(f"Unexpected {s[0]}, expecting {c}", s)
    return func
```


```python
parse(specific_char('x'), "example")
```


```python
parse(specific_char('e'), "example")
```




    ('e', 'xample')




```python
def any_digit() -> GenericParser:
    """Now build a function that returns a parser which parses any digit."""
    def func(s):
        if s[0].isdigit():
            return s[0], s[1:]
        raise ParserError(f"Unexpected {s[0]}, expecting a digit", s)
    return func

parse(any_digit(), "9lives")
```




    ('9', 'lives')




```python
def satisfy(predicate_func: Callable[[character], bool]) -> GenericParser:
    """
    Generic Predicate Parser

    Instead of checking the first character each time, build a function that returns a parser which
    parses any character satisfying the given predicate function.

    """
    def func(s):
        if not s:
            raise ParserError("Empty string")
        if predicate_func(s[0]):
            return s[0], s[1:]
        raise ParserError(f"Unexpected condition", s)
    return func

parse(satisfy(lambda c: c.isdigit()), "7up")
```




    ('7', 'up')




```python
def specific_char(c) -> GenericParser:
    return satisfy(lambda c1: c == c1)

def any_digit() -> GenericParser:
    return satisfy(lambda c: c.isdigit())
```


```python
def compose(p1: GenericParser, p2: GenericParser) -> GenericParser:
    """
    Combine two parsers p1 and p2 into a single parser that applies p1 followed by p2.

    The parsed structure returned is becoming more complex: it is now a tuple (a, b)

    """
    def func(s):
        a, s1 = parse(p1, s)
        b, s2 = parse(p2, s1)
        return (a, b), s2
    return func

parse(compose(specific_char('a'), specific_char('b')), "abcde")
```




    (('a', 'b'), 'cde')




```python
def choice(p1: GenericParser, p2: GenericParser) -> GenericParser:
    """Choice Between Two Parsers"""
    def func(s):
        try:
            return p1(s)
        except ParserError:
            return p2(s)
    return func

parse(choice(specific_char('h'), specific_char('H')), "Hello")
```




    ('H', 'ello')




```python
def multiple_choice(*args) -> GenericParser:
    """Choice Between many Parsers"""
    def func(s):
        for arg in args:
            try:
                return arg(s)
            except ParserError:
                continue
        raise ParserError("No parsers matched", s)
    return func

parse(multiple_choice(specific_char('x'), specific_char('y'), specific_char('z')), "yellow")
```




    ('y', 'ellow')



Let's parse a mathematical expression


```python
def math_op() -> GenericParser:
    plus = specific_char("+")
    minus = specific_char("-")
    mult = specific_char("*")
    div = specific_char("/")
    return multiple_choice(plus, minus, mult, div)

parse(math_op(), "*3")
```




    ('*', '3')




```python
def expression_does_not_work():
    """
    A parser for simple mathematical expressions of the form digit operator digit.
    This will parse but not actually calculate the expression.

    """
    def func(s):
        digit1, s1 = parse(any_digit(), s)
        op, s2 = parse(math_op(), s1)
        digit2, s3 = parse(any_digit(), s2)
        return (int(digit1), op, int(digit2)), s3
    return func

parse(expression_does_not_work(), "3+4")
```




    ((3, '+', 4), '')



Now we will build a parser that actually computes the result of the expression

While the compose functions operates on the unparsed output of the parsers in sequence, the bind function will also take as an argument the output of the first parser. This allows it do things given the context of what was parsed first.


```python
def bind(p1: GenericParser, pf: ParserF) -> GenericParser:
    def func(s):
        a, s1 = parse(p1, s)
        # call the passed in function to get the next parser `p2`. This function take an argument that was produced by the first parser `p1`
        p2 = pf(a)
        b, s2 = parse(p2, s1)
        return b, s2
    return func


def math_op_op() -> GenericParser:
    def string_to_operator(op):
        mapping = {
            "+": operator.add,
            "-": operator.sub,
            "*": operator.mul,
            "/": operator.floordiv
        }
        try:
            return mapping[op]
        except KeyError:
            raise ParserError(f"Unknown operator {op}")

    def op_parser_function(a: Structured) -> GenericParser:
        """
        This is the parser function that takes the structured output of the first parser
        and returns a new parser that will return the operation function corresponding to the parsed operator.

        """
        def string_mapping_parser(s: str) -> tuple[Structured, str]:
            """
            This parser takes the remaining string s and returns the operator function along with the remaining string.
            It's a way of inserting the operator function into the parsing process.
            """
            return string_to_operator(a), s
        return string_mapping_parser

    plus = bind(specific_char("+"), op_parser_function)
    minus = bind(specific_char("-"), op_parser_function)
    mult = bind(specific_char("*"), op_parser_function)
    div = bind(specific_char("/"), op_parser_function)
    return multiple_choice(plus, minus, mult, div)

parse(math_op_op(), "*3")
```




    (<function _operator.mul(a, b, /)>, '3')



Here I'm binding the generic "+" string parser to a function that given an input will return a function that returns the switching operation between the four operations

In other words, parse(math_op_op(), "*3") will chose the 'mult' parser, which is the result of the bind function.
The bind function used the specific_char("*") parser to parse the first character, which will return ("*", "3")

The parser function passed to bind will take the parsed value "*" and swap it for the operator.mul function, returning a new parser that when called with the remaining string "3" will return (operator.mul, "3")

Bind then parses the first character as normal, calls the parser function on its structured output, and then calls the second parser.

So 'plus' now goes
"*3" --> ("*", "3") --> (operator.mul, "3")


```python
def expression_or_digit():
    return multiple_choice(expression_2(), any_digit())  # recursion on expression_2

def expression_2():
    def func(s):
        digit1, s1 = parse(any_digit(), s)
        op, s2 = parse(math_op_op(), s1)
        digit2, s3 = parse(expression_or_digit(), s2)
        return op(int(digit1), int(digit2)), s3
    return func

parse(expression_2(), "3+4*2-1=7")
```




    (7, '=7')




```python

```
