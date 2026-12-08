# Bash Arithmetic

## Purpose

Perform mathematical calculations within
Bash scripts.

## Arithmetic Operators

+ : Addition
- : Subtraction
* : Multiplication
/ : Division
% : Modulus (remainder)
** : Exponentiation

## Arithmetic Expansion

$((expression))

## Examples

echo $((10 + 5))
echo $((10 - 5))
echo $((10 * 5))
echo $((10 / 5))
echo $((10 % 3))
echo $((2 ** 3))

## Using Variables

a=10
b=5

result=$((a + b))
echo "$result"

## Increment and Decrement

count=1

((count++))
((count--))
((count += 5))
((count -= 2))

## Arithmetic Comparisons

((a > b))
((a < b))
((a == b))
((a != b))
((a >= b))
((a <= b))

## Conditional Example

if ((a > b)); then
    echo "a is greater than b"
fi

## Expr Command

expr 10 + 5
expr 10 - 5
expr 10 \* 5
expr 10 / 5

## BC - Decimal Calculations

Bash arithmetic supports integers by default.

Use bc for decimal calculations.

echo "scale=2; 10 / 3" | bc

Output:

3.33

Install on Ubuntu if required:

sudo apt install bc -y

## Common BC Flags

-l : Load standard mathematical library
-q : Suppress startup banner

## Important Notes

Bash integer division discards the
fractional portion.

$(( )) returns the calculated value.

(( )) evaluates an arithmetic expression
and provides an exit status.

Modulus is useful for checking whether
a number is odd or even.
