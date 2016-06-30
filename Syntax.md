# Statement

The simplest form in this language is the statement. 
A statement has the following structure:
`<statement>;`

# Fields

## Creating Fields

`$<name> = 0;`

Fields are only allowd to be created inside functions, otherwise they are invalid.

# Methods

## Creating functions

```
function handler(){
     // Code
};
```

`function <name>(){//Code};`

Functions can be one one or more lines. Statements inside functions are separated by a semicolon.

## Special methods

`register("<question>","<function>");`

Register a question that can be asked with a function that gets executed when it is asked. 

**Planned:** Create placeholders inside the question and get them inside the function associated.

# Data types

All variables are created without specifying the datatype. The datatype can be one of the following:

* Integer
* Float
* Double
* Boolean
* String

# Operators

`+ Addition`

`- Subtraction`

`* Multiplication`

`/ Division`

`% Modulus`

`= Assignment`

`. Concaternate strings`

#Planned Features:

* String
 * replace()
 * trim()
 * length()

* Client
 * getIp()
 * getUserAgent()
 * getBrowser()



