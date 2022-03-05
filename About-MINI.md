> MINI and MINI Core specification are still under development, so their design and features may change in future.

> Features and code examples mentioned below are written according to MINI Core specification.

## Table of contents
1. [About](#About) 
2. [Syntax](#Syntax)
	1. [Types](#Types) 
	2. [Expressions](#Expressions)
	3. [Control instructions](#Control-instructions)
	4. [Precedence](#Precedence) 

## About
[Back to table of contents](#Table-of-contents)

MINI is a stack-oriented language with vast metaprogramming capabilities.

Language design suggests to find use for compiled-specific features for interpreted implementation and vice versa.
Making both types of implementations syntaxicaly close can be used to inline each other, which can effortlessly provide compilation of critical parts of code in interpreted implementation and extensive preprocessing in its compiled version, thus making both implementations interchangeable and complementing.

	!<<"Hello, world!"
	print "Hello, world!" 

## Syntax
[Back to table of contents](#Table-of-contents)

MINI script consists of expressions and control instructions.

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



### Expressions
Sequance of operators and values form expressions.
They are divided into unary (prefix, postfix) and binary.

### Control instructions
|Instruction|Example|Notice|
|---|---|---|
|Value|**foo** := **"bar"**|See [types](#Types) for reference. |
|Operator|foo **:=** "bar"|Any combination and quantity of these symbols: + - / * , . % = < > ^ ~ @ # & $ : \ | ? ! |
|Separator|foo(bar)**;** | | 
|Skip_next|**?true ifTrue;** ifFalse;| Artificially pushed on top of instruction stack. |
|Skip_after_next|**?false** ifTrue; **ifFalse;**| Artificially pushed on top of instruction stack. |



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

