## Formal Grammar (BNF)
This is the formal grammar for the current version of Parakeet
```
<compound statement> ::= <statement> <eol> | <statement> <eol> <compound statement>
<statement>          ::= <expression> | <assign> | <id> | <type declaration>
<expression>         ::= <term> | <expression> "+" <term> | <expression> "-" <term>
<term>               ::= <pow> | <term> "*" <pow> | <term> "/" <pow> | <term> "%" <pow>
<pow>                ::= <factor> | <pow> "^" <factor>
<factor>             ::= <int> | <float> | <str> | <char> | "(" <expression> ")" | <id>
<string>             ::= """ <string contents> """ | "'" <string contents> "'"
<string contents>    ::= "" | <char> <string contents>
<int>                ::= "" | <num> <int>
<float>               ::= "" | <int> "." <int>
<num>                ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
<char>               ::= -- Any Unicode Character --
<alphabetic char>    ::= -- Any Alphabetic Character --
<assign>             ::= "let" <id> "=" <expression>
<id>                 ::= <alphabetic char> <string contents>
<eol>                ::= "\n" | ";"
<type declaration>   ::= <id> ":" <type>
<type>               ::= "Int" | "Float" | "Char" | "String"
```
> [BNF Wikipedia Page](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form)