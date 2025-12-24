# What is this module?

`ComplexNumber` is a Luau module that adds the ability to create and handle **complex numbers** for the language. This module is inspired by the [cmath module](https://docs.python.org/3/library/cmath.html) in Python, a built-in module with the same purpose.

Throughout the history of Lua, there seems to be no intentions on implementing complex numbers as a built-in feature, unlike Python. That means, it is very unlikely that Luau will receive this addition for itself.

Fortunately, with the this *open-sourced* module, you no longer have to worry about manually handling them anymore! This module has already taken care for you the dreadful computations needed via creating `ComplexNumber` objects! All you have to do is instruct them to do their work and watch the magic happen.

This module works for pure Luau.

# Author's note

Thank you for using the **ComplexNumber** module!

This module was originally made as a personal coding for typechecking, learning how **O**bject-**O**rientated **P**rogramming (OOP) is applied for a (Luau) module, and an opportunity for Abby to learn complex numbers.

It should be noted that in Luau, and similarly in Lua, they only allow prototype-based programming, which is a style of OOP.

~ ComplexNumber module made by Abby (@EternalAbby)

# Documentation

*Limitations:*

1. As of v1.0.0, due to current limitations with user-generated function descriptions in `Roblox Studio`. `Metamethod`s will not have their function descriptions stated. Other categories are not affected.

2. As of v1.0.0, this module does not support `number` primitive types that are special. That are, `math.huge` (inf) and `nan` (not a number). As such, it is recommended to avoid using these values with this module. Until supported, any mentions of a `number` primitive type will not include these values.

3. As of v1.0.0, there are currently no methods of properly checking whether or not the objects passed through the functions are valid types for this module (that are, `RawComplexNumber` and `ComplexNumber`). Therefore, there may be unexpected results when false-positive happens after the assertions. It is recommended to ensure that this case never happens in your code.

## Definitions

These are definitions that are used throughout the module and this documentation.

### self

---

For methods, raw methods, and metamethods work on `ComplexNumber` objects, `self` is defined to be the `ComplexNumber` object that called the respective methods. In Luau, this is the first parameter when the function is called as a method via the `:` operator.

Although this module allows `ComplexNumber` objects to perform operations *for* other `RawComplexNumber` and `ComplexNumber` objects, it is recommended that this should not be done for [performance reasons](https://luau.org/performance#fast-method-calls).

### RawComplexNumber export type

---

A valid `RawComplexNumber` *object* is defined to be a valid `RawComplexNumber` *type*.

A valid `RawComplexNumber` *type* is defined to be a `table` primitive type, which includes a `real` key and a `complex` key. Both keys **must** have a value set to a `number` primitive type, as seen in the code block below.

*Note: It does not matter if there any keys besides the ones listed as they will be ignored by the module.*

```lua
export type RawComplexNumber = {
	["real"]: number,
	["complex"]: number
}
```

### ComplexNumber export type

---

A valid `ComplexNumber` *object* is defined to be a valid `ComplexNumber` *type*.

A valid `ComplexNumber` *type* is defined to be a `table` primitive type, which includes a `real` key and a `complex` key. Both keys **must** have a value set to a `number` primitive type, as seen in the code block below.

Along with that, it must also contain a `metatable` with the `__metatable` metamethod set to `"ComplexNumber"`. This `metatable` should be set from the module itself. However, because there are no proper checks in place, this can be bypassed by as a false-positive, see limitation 3.

*Note: It does not matter if there any keys besides the ones listed as they will be ignored by the module. Every `ComplexNumber` objects successfully created from this module will always be a valid one.*

```lua
export type ComplexNumber = setmetatable<{
	["real"]: number,
	["complex"]: number
}, typeof(module)>
```

### AnyNumber type

---

This type is used internally. It represents every possible number types that the module works with.

```lua
type AnyNumber = ComplexNumber | RawComplexNumber | number
```

### ComplexOnly type

---

This type is not used internally. It represents only `ComplexNumber` types or `number` primitive types as purely-imaginary complex numbers.

```lua
type ComplexOnly = ComplexNumber | number
```

### RawComplexOnly type

---

This type is not used internally. It represents only `RawComplexNumber` types or `number` primitive types as purely-imaginary complex numbers.

```lua
type RawComplexOnly = RawComplexNumber | number
```

### ObjectOnly type

---

This type is used internally. It represents only either `ComplexNumber` or `RawComplexNumber` types.

```lua
type ObjectOnly = ComplexNumber | RawComplexNumber
```

## Constructors

These are constructors that are defined within this module. These can be used by the users to create a new `ComplexNumber` object by specifying the appropriate types for the parameters.

### .newRaw(real: number, complex: number): RawComplexNumber

---

Creates a new `RawComplexNumber` object using the `real` and `complex` parameters.

The components used by this constructor is valid for both the general form (real, complex) and the rectangular form (x-axis, y-axis) of complex numbers.

Returns the new `RawComplexNumber` object. If failed, throws an assertion error.

If you would like the main object, `ComplexNumber`, please use `.new()` constructor or its variants listed with that constructor.

### .new(real: number, complex: number): ComplexNumber

---

Creates a new `ComplexNumber` object using the `real` and `complex` parameters.

The components used by this constructor is valid for both the general form (real, complex) and the rectangular form (x-axis, y-axis) of complex numbers.

Returns the new `ComplexNumber` object. If failed, throws an assertion error.

Alternatively, for constructing a new `ComplexNumber` object;

- From a valid `RawComplexNumber` type, use the `.fromRaw()` constructor instead.
- From the polar form, use the `.fromPolar()` constructor instead.

### .real_unit(): ComplexNumber

---

This constructor essentially creates and returns a unit for the real component.

Returns a `ComplexNumber` object that is equivalent to (1 + 0𝒊).

### .complex_unit(): ComplexNumber

---

This constructor essentially creates and returns the imaginary unit.

Returns a `ComplexNumber` object that is equivalent to (0 + 1𝒊).

### .fromRaw(raw: RawComplexNumber): ComplexNumber

---

Creates a new `ComplexNumber` object using the `raw` parameter. `raw` **must** be a valid `RawComplexNumber` type. This type is defined in the `Definitions` section.

The components used by this constructor is valid for both the general form (real, complex) and the rectangular form (x-axis, y-axis) of complex numbers.

Returns the new `ComplexNumber` object. If failed, throws an assertion error.

Alternatively, for constructing a new `ComplexNumber` object;

- From the general/rectangular form, use the `.new()` constructor instead.
- From the polar form, use the `.fromPolar()` constructor instead.

### .fromPolar(magnitude: number, argument: number): ComplexNumber

---

Creates a new `ComplexNumber` object from the `magnitude` and `argument` (angle value is in radians) parameters.

The components of this constructor is valid for the polar form (magnitude, argument) of complex numbers.

Returns the new `ComplexNumber` object. If failed, throws an assertion error.

Alternatively, for constructing a new `ComplexNumber` object;

- From the general/rectangular form, use the `.new()` constructor instead.
- From a valid `RawComplexNumber` type, use the `.fromRaw()` constructor instead.

## Functions

These are functions that are defined within this module. These can be used by the users as a module built-in quality of life.

### .cis(theta: number): ComplexNumber

---

Creates a new `ComplexNumber` object that is the result of computing the `cis()` trigonometry function using the `theta` (angle value is in radians) parameter.

This function is equivalent to computing the trigonometry expression: `cos(theta) + 𝒊 sin(theta)`. Subsequently, it is also the result of Euler's formula: `e^(i * theta) = exp(𝒊 * theta)`.

For a quick summary, this is due to the forumla's property, which states: "...establishes the relationship between the trigonometric functions and the complex exponential function" (Wikipedia). For more details, please refer to the [Wikipedia](https://en.wikipedia.org/wiki/Euler%27s_formula) page for Euler's formula.

Returns the new `ComplexNumber` object. If failed, throws an assertion error.

## Methods

These are methods that are defined within this module. These can be used by the users to perform simple operations on the `ComplexNumber` object, `self`.

### :clone(): ComplexNumber

---

Creates a new copy of the `ComplexNumber` object, whose components are from `self`.

Returns a new `ComplexNumber` object

### :magnitude(): number

---

Computes the magnitude (modulus/absolute value) of `self`.

Returns the result.

Alternatively, you can use the `__len()` metamethod with the `#` operator for the same result.

### :argument(): number

---

Computes the argument (counter-clockwise angle from the positive real axis on the complex plane) of `self`.

Returns the result (in radians).

### :conjugate(): ComplexNumber

---

Creates a new `ComplexNumber` object that is the complex conjugate of `self`.

Returns the new `ComplexNumber` object.

If creating a new `ComplexNumber` object is undesirable, use the `:raw_conjugate()` raw method instead.

### :polar(): (number, number)

---

Computes both the magnitude and the complex argument of `self`.

Returns the `magnitude` and the `argument`.

## Raw Methods

These are raw methods that are defined within the module. These can be used by the user to have more control over the modifications of a valid `RawComplexNumber` object, or a valid `ComplexNumber` object.

It is possible to specify as many valid `RawComplexNumber` object and valid `ComplexNumber` object as you like. The raw methods will *iteratively* compute the operands from left to right (or in other words, from the first argument to the last argument) to `self`.

Some raw methods are similar to their `Method` and `Metamethod` counterparts, except they will modify the left-most operand components, or `self`, instead of creating a new `ComplexNumber` object. These modifications are done so that it doesn't exhaust memory usages.

Some raw methods are similar to their `Method` counterparts, except they allow valid `RawComplexNumber` objects as their parameters.

As of v1.1.0, support for `number` primitive types are not implemented, yet. However, you can easily create a `RawComplexNumber` object as a workaround for now.

## Raw Methods - Basic Arithmetic Operation

This sub-section includes every raw methods that are the equivalent counterparts of the `Metamethods - Basic Arithmetic Operation` section.

### :raw_unm(): boolean

---

Modify the components of `self` to its additive inverse.

### :raw_add(...: AnyNumber): boolean

---

Modify the components of `self` by performing addition to it for each operand.

### :raw_sub(...: AnyNumber): boolean

---

Modify the components of `self` by performing subtraction to it for each operand.

### :raw_mul(...: AnyNumber): boolean

---

Modify the components of `self` by performing multiplication to it for each operand.

### :raw_div(...: AnyNumber): boolean

---

Modify the components of `self` by performing division to it for each operand.

At any point, attempting to divide by 0 (or the complex number, `0 + 0𝒊`) will throw an error.

### :raw_idiv(...: AnyNumber): boolean

---

Modify the components of `self` by performing int division to it for each operand.

For each operand, the int division property will take affect. That means, the quotient after each operation is floored.

At any point, attempting to divide by 0 (or the complex number, `0 + 0𝒊`) will throw an error.

### :raw_mod(): nil

---

Although this raw method is defined in the source code, it does not have any functionality. This raw method is planned to be added.

*Note: As of v1.1.0, attempting to use this raw method will always throw an error.*

### :raw_pow(...: AnyNumber): boolean

---

Modify the components of `self` by performing exponentiation to it for each operand.

Here's a list of every edge cases and its return values.

| Index | Edge case          | Result                                                         |
|-------|--------------------|----------------------------------------------------------------|
| 1     | 0 ^ 0              | 1 + 0𝒊                                                         |
| 2     | 0 ^ purely-complex | Error: Undefined limit behavior for purely imaginary exponent. |
| 3     | 0 ^ +real          | 0 + 0𝒊                                                         |
| 4     | 0 ^ -real          | Error: Attempted to perform division by zero.                  |

*Note: For case 1 and 3, the returned value is a new `ComplexNumber` object, not a `number` primitive type.*

## Raw Methods - Equality Comparison

This sub-section includes every raw methods that are the equivalent counterparts of the `Metamethods - Equality Comparison` section.

### :raw_eq(...: ObjectOnly): boolean

---

Returns a `boolean` determining whether `self` is equivalent to every operands by comparing the `magnitude`.

### :raw_lt(...: ObjectOnly): boolean

---

Returns a `boolean` determining whether `self` is less than every operands by comparing the `magnitude`.

### :raw_le(...: ObjectOnly): boolean

---

Returns a `boolean` determining whether `self` is less than or equal to every operands by comparing the `magnitude`.

### :raw_gt(...: ObjectOnly): boolean

---

Returns a `boolean` determining whether `self` is greater than every operands by comparing the `magnitude`.

### :raw_ge(...: ObjectOnly): boolean

---

Returns a `boolean` determining whether `self` is greater than or equal to every operands by comparing the `magnitude`.

## Raw Methods - Method Counterpart

This sub-section includes every raw methods that are the equivalent counterparts of the `Methods` section.

### :raw_clone(): RawComplexNumber

---

Similar to `:clone()` method.

Returns a new `RawComplexNumber` object whose components are from `self`.

### :raw_magnitude(): number

---

Similar to `:magnitude` method.

Returns the result.

### :raw_argument(): number

---

Similar to `:argument` method.

Returns the result.

### :raw_conjugate(): boolean

---

Modify `self` to its conjugate.

Returns `true`

## Raw Methods - Other

Similar to the `Metamethods - Other` section, these do not have any proper classifications.

### :raw_tostring(representation: ("general" | "rectangular" | "polar" | "euler")?): string

---

Creates a new `string` that is formatted to display `self`, according to the `representation` parameter.

By default, `representation` is set to display in the `"general"` form. If `representation` is not set, or it is set to an invalid mode, the default will be used.

Returns the formatted `string` to display `self`.

## Metamethods

These are metamethods defined within the module. These can be used by the users by following the syntactic sugar of traditional metamethods.

Some metamethods create a new `ComplexNumber` object to store their result. This allows easier access to the original `ComplexNumber` objects that performed those operations. If this functionality is undesirable, please refer to the `Raw Methods` section, includes equivalent methods to ones listed here, but modify the components of `self` instead.

## Metamethods - Initial

These are essentially properties within the `metatable` for `ComplexNumber` objects.

### .__index()

---

This metamethod points to an internal table which stores all methods for `ComplexNumber` object.

With this metamethod, it makes **O**bject-**O**rientated **P**rogramming (OOP) possible by allowing syntactic sugar for `ComplexNumber` objects.

### .__newindex()

---

Throws an error if you attempt to create a new key/index.

### .__metatable

---

Returns the string `"ComplexNumber"` when using `getmetatable()` on a `ComplexNumber` object.

## Metamethods - Basic Arithmetic Operation

These metamethods define the syntactic sugar for `ComplexNumber` objects to perform basic arithmetic operations.

### .__unm(a: ComplexNumber): ComplexNumber

---

Creates a new `ComplexNumber` object that is the additive inverse of `a`.

Returns the new `ComplexNumber` object. If `a` is not a `ComplexNumber`, throws an error.

### .__add(a: AnyNumber, b: AnyNumber): ComplexNumber

---

Creates a new `ComplexNumber` object that is the sum of `a` and `b`.

Returns the new `ComplexNumber` object. If neither `a`, or `b` is the correct type, throws an error.

### .__sub(a: AnyNumber, b: AnyNumber): ComplexNumber

---

Creates a new `ComplexNumber` object that is the difference of `a` and `b`.

Returns the new `ComplexNumber` object. If neither `a`, or `b` is the correct type, throws an error.

### .__mul(a: AnyNumber, b: AnyNumber): ComplexNumber

---

Creates a new `ComplexNumber` object that is the product of `a` and `b`.

Returns the new `ComplexNumber` object. If neither `a`, or `b` is the correct type, throws an error.

### .__div(a: AnyNumber, b: AnyNumber): ComplexNumber

---

Creates a new `ComplexNumber` object that is the ratio of `a` and `b`.

Attempting to divide by 0 will throw an error.

Returns the new `ComplexNumber` object. If neither `a`, or `b` is the correct type, throws an error.

### .__idiv(a: AnyNumber, b: AnyNumber): ComplexNumber

---

Creates a new `ComplexNumber` object that is the ratio of `a` and `b`. Then, takes the integer representation for each part.

Attempting to divide by 0 will throw an error.

Equivalent to using `.__div()` metamethod, then applying `math.floor()` to the real and imaginary parts.

Returns the new `ComplexNumber` object. If neither `a`, or `b` is the correct type, throws an error.

#### .__mod(a: AnyNumber, b: AnyNumber): nil

Although this metamethod is defined in the source code, it does not have any functionality. This method is planned.

As of v1.0.0, attempting to use the `%` operator will always throw an error.

### .__pow(a: AnyNumber, b: AnyNumber): ComplexNumber

---

Creates a new `ComplexNumber` object that is the exponentiation of `a` and `b`.

Here's a list of every edge cases and its return values.

| Index | Edge case          | Result                                                         |
|-------|--------------------|----------------------------------------------------------------|
| 1     | 0 ^ 0              | 1 + 0𝒊                                                         |
| 2     | 0 ^ purely-complex | Error: Undefined limit behavior for purely imaginary exponent. |
| 3     | 0 ^ +real          | 0 + 0𝒊                                                         |
| 4     | 0 ^ -real          | Error: Attempted to perform division by zero.                  |

*Note: For case 1 and 3, the returned value is a new `ComplexNumber` object, not a `number` primitive type.*

Returns the new `ComplexNumber` object. If neither `a`, or `b` is the correct type, throws an error.

## Metamethods - Equality Comparison

All of these metamethods compute the magnitude of both `a` and `b` to compare. Internally, only the dot product is computed to reduce 2 `sqrt` operations.

All of these metamethods only fire when both `a` and `b` have this `metatable`. For reasons why, refer to this [link here](https://create.roblox.com/docs/luau/metatables#metamethods). Properties of `.__lt` and `.__le` are also described in the link.

An optimization used is to calculate the dot product of the `ComplexNumber` instead of the magnitude to reduce 1 `sqrt` operation. This is because calculating the magnitude is essentially calculating the dot product then performing `sqrt`.

### .__eq(a: ComplexNumber, b: ComplexNumber): boolean

---

Determines whether both `a` and `b` are *equivalent* (or the expression `a == b`).

Returns `true` if equivalent. Otherwise, returns `false`.

### .__lt(a: ComplexNumber, b: ComplexNumber): boolean

---

Determines whether `a` is *strictly less than* `b` (or the expression `a < b`).

Because this is also used for *strictly greater than*, this metamethod is equivalent to determining whether `b` is *strictly greater than* `a` (or the expression `b > a`).

Returns `true` if `a` is strictly less than `b`. Otherwise, returns `false`.

### .__le(a: ComplexNumber, b: ComplexNumber): boolean

---

Determines whether `a` is *less than or equal to* `b` (or the expression `a <= b`).

Because this is also used for *greater than or equal to*, this metamethod is equivalent to determining whether `b` is *greater than or equal to* `a` (or the expression `b >= a`).

Returns `true` if `a` is less than or equal to `b`. Otherwise, returns `false`.

## Metamethods - Other

These don't have any proper classifications, so they are placed here.

### .__len(self: ComplexNumber): number

---

Computes the magnitude (modulus/absolute value) of the ComplexNumber object.

Returns the result.

Alternatively, you can call the `:magnitude()` method with the same result. Internally, this metamethod directs to the method.

### .__tostring(self: ComplexNumber): string

---

Creates a new `string` that is formatted to display `self`, The representation is in general form, similar to that of the built-in `cmath` module in Python.

For more functionality in displaying the `string`, use the `:raw_tostring()` raw method instead.

Returns the formatted `string` to display `self`.

**EXAMPLE CODE:**

`ServerScriptService.Script`

```lua
local ComplexNumber = require(path.to.module)
local num = ComplexNumber.new(2, 3)
print(num) -- using print() calls __tostring
```

`Output`

```lua
(2 + 3𝒊)
```

# External links

Here are a list of links that were used to make this module. Please feel free check them out if you find any of them interesting.

**Make sure that the links that you are clicking is a safe link.**

- Wikipedia:
 	- <https://en.wikipedia.org/wiki/Complex_number>
 	- <https://en.wikipedia.org/wiki/Euler%27s_formula>

- Wolfram MathWorld
 	- <https://mathworld.wolfram.com/ComplexArgument.html>
 	- <https://mathworld.wolfram.com/ComplexExponentiation.html>

# Formulas

These are formulas that are used within the module. In some edge cases, they are chosen by programming convention. If the result is unexpected, it may be a bug. Refer to the Wikipedia in `External links`.

\* Let `a = x + y𝒊` and `b = u + v𝒊` be two complex numbers in its general form, with `x`, `u` be their respective real parts and `y`, `v` be their respective imaginary part, with an imaginary unit defined as `√(-1) = 𝒊`. From these definitions, the following formulas are derived;

## Complex Addition

```txt
a + b
= (x + y𝒊) + (u + v𝒊)
= (x + u) + (y + v)𝒊
```

## Complex Subtraction

```txt
a - b
= (x + y𝒊) - (u + v𝒊)
= (x - u) + (y - v)𝒊
```

## Complex Multiplication

```txt
a * b
= (x + y𝒊) * (u + v𝒊)
= (x * u) + (x * v𝒊) + (y𝒊 * u) + (y𝒊 * v𝒊)
= (x*u - y*v) + (x*v + y*u)𝒊										 (𝒊^2 = -1)
```

## Complex Division

```txt
a / b						  (b must be a nonzero complex number, b != 0 + 0𝒊)
= a*b' / |b|^2
= (x + y𝒊)*(u - v𝒊) / (u^2 + v^2)
= [(x*u + y*v) + (x*v - y*u)𝒊] / (u^2 + v^2)
= (x*u + y*v) / (u^2 + v^2)  +  (x*v - y*u)𝒊 / (u^2 + v^2)
  ---------- real ---------     ------- imaginary -------
```

## Complex Exponentiation

```txt
a ^ b
= (a ^ u) * (a ^ v𝒊)
   Term 1    Term 2
```

**Term 1:**

```txt
(a ^ u)
= (( r * exp(𝒊 * theta) ) ^ u)									  (let r = |a|)
= r^u * exp(𝒊 * theta * u)
= (x^2 + y^2) ^ (u/2) * cis(theta * u)
```

**Term 2:**

```txt
(a ^ v𝒊)
= exp(v𝒊 * ln(r*exp(𝒊 * theta)))			 (exponentiation, let theta = arg(a))
= exp(v𝒊 * (ln(r) + 𝒊 * theta))										   (expand)
= exp(-v * theta) * exp(𝒊 * v * ln(r))					(distribute and expand)
= exp(-v * arg(a)) * cis(v * ln(r))
```

**Substitute back:**

```txt
(a ^ u) * (a ^ v𝒊)
= [ (x^2 + y^2) ^ (u/2) * cis(theta * u) ] * [ exp(-v * arg(a)) * cis(v * ln(r)) ]
= (x^2 + y^2) ^ (u/2)  *  exp(-v * arg(a))  *  cis(u*arg(a) + v*ln(x^2 + y^2)/2)
  ----- term 1 ------     ---- term 2 ----     ------------ term 3 -------------
```

## Complex Conjugate

```txt
a = x + y𝒊 -> a' = x - y𝒊
```

## Complex Argument

Counter-clockwise angle of a complex number from the positive real axis in the complex plane.

```txt
a = x + y𝒊
arg(a) = arg(x + y𝒊) = atan2(y/x)
```

## Complex Modulus (Magnitude/Absolute value)

```txt
a = x + y𝒊
-> |a| = √(x^2 + y^2)									  (Pythagorean theorem)
```

## Euler's Formula

```txt
a = x + y𝒊 = e^(i * x) = exp(𝒊 * x) = cos(x) + 𝒊 sin(x)
```

## cis(theta) Trigonometric Function

Euler's formula written as a trig function. This is how the module evaluates Euler's formula.

```txt
cis(theta) = cos(theta) + 𝒊 sin(theta) = exp(𝒊 * theta)
```

## Polar Form

```txt
a = x + y𝒊
= |a| * (cos(arg(a)) + 𝒊 sin(arg(a)))
= |a| * cis(arg(a))
```

## Rectangular Form

This is represented as a point on the complex plane.

```txt
a = x + y𝒊
-> a = (x, y)
```
