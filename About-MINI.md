_Language itself is still under development, so its design and features may change in future._
***
MINI is a stack-oriented language with vast metaprogramming capabilities.

Language design suggests to find use for compiled-specific features for interpreted implementation and vice versa.
Making both types of implementations syntaxicaly close can be used to inline each other, which can effortlessly provide compilation of critical parts of code in interpreted implementation and extensive preprocessing in its compiled version, thus making both implementations interchangeable and complementing. 