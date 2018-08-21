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
Signed 0, signed Infinity and NaN are supported.
```
probe to-bignum "1.#INF"
1.#INF
probe to-bignum "1.#NaN"
1.#NaN
probe to-bignum "-0"
0
```

### Conversion
* Convert to integer. If the bignum value is not in the range of a 32-bit integer, throw out an error.
```
n: make bignum! 100
i: to-integer n
100
probe type? i
integer!
```
```
n: make bignum! "99e200"
i: to-integer n
*** Script Error: integer! overflow/underflow
*** Where: to
*** Stack: to-integer  
```
* Convert to float.
```
n: make bignum! 10.6
i: to-float n
10.6
```
```
n: make bignum! "99e600"
i: to-float n
1.#INF
```
* Convert to binary. Note that the fraction digits of a bignum value will be omitted.
```
n: make bignum! 10000
to-binary n
#{2710}
```
```
n: make bignum! 10000.123
to-binary n
#{2710}
```

### Related
Use bignum? to determine whether a value is a bignum! datatype.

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
probe to-bignum 100
100
```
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