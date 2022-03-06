> MINI and MINI Core specification are still under development, so their design and features may change in future.

> Features and code examples mentioned below are written according to MINI Core specification.

## Table of contents
1. [About](#About) 
2. [Syntax](#Syntax)
	1. [Types](#Types) 
	2. [Expressions](#Expressions)
	3. [Control instructions](#Control-instructions)
	4. [Precedence](#Precedence)
3. ["OOP"](#"OOP") 
4. [Stacks](#Stacks)
	1. [Instruction stack](#Instruction-stack)
	2. [Context stack](#Context-stack)

## About
[Back to table of contents](#Table-of-contents)

MINI is a stack-oriented language with vast metaprogramming capabilities.

Language design suggests to find use for compiled-specific features for interpreted implementation and vice versa.
Making both types of implementations syntaxicaly close can be used to inline each other, which can effortlessly provide compilation of critical parts of code in interpreted implementation and extensive preprocessing in its compiled version, thus making both implementations interchangeable and complementing.

	!<<"Hello, world!"
	print "Hello, world!" 

## Syntax
[Back to table of contents](#Table-of-contents)

MINI script is a sequence of [values](#Types) , [operators](#Operators) and [control instructions](#Control-instructions) .

### Operators
Sequence of operators and values form expressions.
They are divided into unary (prefix, postfix) and binary.

***Prefix operators*** take form of an operator followed by value:

`++foo`

Also having empty parenthesis equals to invoking "empty" operator:

`()foo`

Same rules apply to ***postfix operators***:

`foo++`

`foo()`

***Binary operators*** are two values with operator in between:

`2+2`

`2 + 2`

Empty versions:

`int64 num`

`int64()num`

For historical reasons and due to widespread of empty binary operators, they are also called ***coalescing operators***.

### Precedence
Expressions are left-associative, but priority can be changed by spacing and parenthesis.

> `1 + 2 * 3`
> 
> *Result:* 9

> `1 + (2 * 3)`
> 
> *Result:* 7

> `1 + 2*3`
> 
> *Result:* 7

Expressions in parenthesis are executed first, until they are reduced to single value. 
> `!<< 2*(-1+2)
>
> *Result:* 2

> `(int8)127`
>
> *Result:* 127 casted from int64 to int8

###Context
In a broad sense, context is a value that changes execution behavior. 
Contexts are usually delimited by braces `{`, `}`. 
For example:
`"Print me"{ !<< ^0 }`
Code above will print "Print me", as it refers to the top of the [stack context](#Stack-context).

Tables in context are namespaces:
`table outer := +table{
   int64 foo = 7;
   table inner = +table{
      int64 foo = 3;
   }
}`
Variable declaration (type and vacant name) executes for the topmost table in the [context stack](#Context-stack). 

Also type or class specific behavior can be defined upon entering and exiting the context:

``+Text{
   Unescaped text "'`
   Tabs and newlines are preserved.
}``

Entering the context of instance of Text invokes function that switches program lexer, which treats all text until "}" as string, and exiting the context will switch old lexer back.

### Types
|Type|Example|Notice|
|---|---|---|
|Name|`example`| |
|String|`"example"` | |
|Number|`12345`| Variable size integer.|
|Rational|`3.14`| Variable size rational number. |
|Tuple|`[123; "str"; +obj[]]`||
|int8, int16, int32, int64, uint8, uint16, uint32, uint64|`(int8)12345`, `(int16)12345`, `(int32)12345`, `(int64)12345`, `(uint8)12345`, `(uint16)12345`, `(uint32)12345`, `(uint64)12345`| System-specific types. |
|Table| `+Table{ name := value; }` | Dictionary with string key and any value type. |
|Object| `+Complex[0.5; 0.5]` |  "Instance" of table|
|Native library| `DLL('../Libraries/MathLib.dll'){ power[2; 10] }` | Grants access to dynamic-link libraries. |

### Control instructions
|Instruction|Example|Notice|
|---|---|---|
|Value|**foo** := **"bar"**|See [types](#Types) for reference. |
|Operator|foo **:=** "bar"|Any combination and quantity of these symbols: + - / * , . % = < > ^ ~ @ # & $ : \ | ? ! |
|Separator|foo(bar)**;** | | 
|Skip_next|**?true ifTrue;** ifFalse;| Artificially pushed on top of instruction stack. |
|Skip_after_next|**?false** ifTrue; **ifFalse;**| Artificially pushed on top of instruction stack. |

## "OOP"


## Stacks
[Back to table of contents](#Table-of-contents)

### Instruction stack

### Context stack



