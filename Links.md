# Formulae

Flowsheet Links use lua for their formula language.

The resulting value of the node will be the result of the formula's expression.

Currently, Flowsheet Link formula is based on GDScript, and so includes various in-built methods from that.

> [!WARNING]
> Link formula are currently subject to breaking change

## Arithmetic

Link formulae support basic arithmetic, like addition, subtraction, multiplication, and division.

  - `IN + OUT`
  - `IN - OUT`
  - `IN * OUT`
  - `IN / OUT`

`HIGHEST(2, 10)` will return 10
`LOWEST(2, 10)` will return 2

  - `POW`
  - `ROUND_DOWN`
  - `ROUND_UP`
  - `ROUND`

## Conditions

You can use the `IF` expression to check for a condition and return one of two options based on the condition. 

The following example will return the absolute value of the input node's value, assuming it is a number of some sort.

`IF(IN > 0, IN, -IN)`

`AND(a, b)`
`OR(a, b)`
`NOT(a)`


## Type Changes

You can convert numbers (or any value) to text with the `TEXT` expression.

The following example will return the text "23", rather than the number 23.

`TEXT(23)`

## Text Functions

`LENGTH("Hello")` will return 5

