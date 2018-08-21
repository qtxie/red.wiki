### Concept
The bignum! datatype is used for arbitrary-precision decimal and non-decimal arithmetic.

### Format
No literal format for now.

### Creation
Use the `to-bignum` function or `make` to convert string!, integer!, float!, or block! datatypes to a big number:

```
probe to-bignum "123.45"
123.45
```
```
probe to-bignum 123
123
```
```
probe to-bignum -123.8
-123.8
```
```
probe to-bignum 12.3
12.3
```
and a base can be specified in a block.
```
probe to-bignum [-123 10]
-123
```
```
probe to-bignum [1011 2]
11
```

### Related
Use bignum? to determine whether a value is an bignum! datatype.

```
n: make bignum! 123
print bignum? n
true
```

Use the `form` and `print` functions to print a `bignum` value in its simplest form:

* integer. If it can be represented as one.
* decimal without exponent. If it's not too big or too small.
* scientific notation. If it's too big or small.

For example,
```
probe to-bignum 123.4
123.4
```
```
probe form to-bignum "9.999e+499"
9.999e+499
```

Use the `mold` function to print a `bignum` value in its loadable form:
```
probe mold to-bignum 123.4
make bignum! 123.4
```
```
probe mold to-bignum "9.999e+499"
make bignum! 9.999e+499
```
```
probe mold to-bignum [1011 2]
make bignum! 11
```

### Config
TBD: find a good way to set the properties of the big number.
* The maximum number of decimal places of the results of operations involving division.
* The rounding mode.
* The exponent value(s) at which `form` returns exponential notation.