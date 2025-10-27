# What is this module?

`Matrix` is a Luau module that allows creating and handling matrices in Luau! There are a total of 3 matrix types to choose from, with each having their own strengths and weaknesses that you can use for your projects. Those are: `Matrix`, `StaticMatrix`, and `DynamicMatrix`.

Here's a quick summary of each one:

- `Matrix` objects allow you to perform math and size manipulations, with the cost of memory for resizing.
- `StaticMatrix` objects allow you to perform math and has better memory management, with the loss of size manipulations.
- `DynamicMatrix` objects allow you to create N-dimensional arrays and your own size manipulations, but cannot perform math.

More details about each object are in the [Documentation - Definitions](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau/wiki/Matrix#Definitions) section.

This module was created to provide ease of use when dealing with matrices as they can be difficult to comprehend without prior math knowledge. With this module, all you need to know is how you should use the matrices at its true potential!

# Author's note

Thank you for using the **Matrix** module.

This module was made as an opportunity for Abby (@EternalAbby) to learn matrices in math.

~ Matrix module made by Abby (@EternalAbby)

# Documentation

## Definitions

Here are definitions that are defined and used within the module and throughout this documentation.

### number type

---

All numbers handled by this module cannot be inf or nan. A `number` type that aren't these special numbers are considered valid numbers.

### self

---

This refers to the object that called the method.

### Matrix

---

This type is used to define `Matrix` objects. A valid `Matrix` object is defined to have the keys and value types listed in the type below.

```lua
export type Matrix = setmetatable<{
	["_entries"]: {[number]: {number}},
	["_size"]: {[number]: number}
}, typeof(matrix)>
```

`Matrix` objects are 2D arrays. They can be accessed via `tbl[x][y]` or the `:getentry()` method, which may be safer to use. This object is created to be able to perform basic operations in math and resize operations. If resizing is not needed, `StaticMatrix` objects should be used instead for better memory management.

`number` in `_entries` must not be inf or nan.

### StaticMatrix

---

This type is used to define `StaticMatrix` objects. A valid `StaticMatrix` object is defined to have the keys and value types listed in the type below.

```lua
export type StaticMatrix = setmetatable<{
	["_entries"]: {[number]: number},
	["_size"]: {[number]: number}
}, typeof(static)>
```

`StaticMatrix` objects are 1D arrays, unlike `Matrix` objects which are 2D arrays. They can perform basic operations in math like `Matrix` objects, but are not able to perform resize operations. This is to allow better memory management for the users. If resizing is needed, `Matrix` objects should be used instead for that purpose.

`number` in `_entries` must not be inf or nan.

### RepeatingEntry

---

This type is used in the `DynamicMatrix` type. It points back into itself or a `number` type.

```lua
type RepeatingEntry = {RepeatingEntry | number}
```

### DynamicMatrix

---

This type is used to define `DynamicMatrix` objects. A valid `DynamicMatrix` object is defined to have the keys and value types listed in the type below.

```lua
export type DynamicMatrix = {
	["_entries"]: RepeatingEntry,
	["_size"]: {[number]: number}
}
```

Unlike `Matrix` and `StaticMatrix` objects, `DynamicMatrix` objects provide a constructor to create N-dimensional arrays. This object does not include a metatable and the module does not have any functions to extend it. You are given the freedom to create your own math operations, resizing operations, or any other operations.

`number` in `_entries` can be inf or nan as they are not handled by the module.

## Constructors

These are constructors that are defined within this module. These can be used to create `Matrix`, `StaticMatrix`, or `DynamicMatrix` objects.

### .newMatrix(fill: number, m: number, n: number): Matrix

---

Creates a new `Matrix` object.

If the `fill` parameter is not a valid `number` type, it is defaulted to `0`.

The `m` and `n` parameters represents the sizes of the layers in the object.

Both `m` and `n` must be valid `number` types.

Returns a `Matrix` object.

### .newStatic(fill: number, m: number, n: number): StaticMatrix

---

Creates a new `StaticMatrix` object.

If the `fill` parameter is not a valid `number` type, it is defaulted to `0`.

The `m` and `n` parameters represents the sizes of the layers in the object. Although this object is represented as a 1D array, this is still needed to perform math operations.

Returns a `StaticMatrix` object.

### .newDynamic(fill: number, ...: number): DynamicMatrix

---

Creates a new `DynamicMatrix` object.

Although the `fill` parameter is set to `number` type, any types are allowed. However, it is recommended to continue using the `number` type.

The `...` parameter represents the size of each axis of the `DynamicMatrix` object. Every subsequent layer is represented by the index within that parameter.

Returns a `DynamicMatrix` object.

## Matrix - Methods

### :addrow(m: number, fill: number, ignore_OOB: boolean?): boolean

---

Inserts a new row at `m` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, prev_m]`. Otherwise, throws an assertion error if `m` is out of bounds.

Returns `true`.

### :clrrow(m: number, ignore_OOB: boolean?): boolean

---

Removes the row at `m` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, prev_m]`. Otherwise, throws an assertion error if `m` is out of bounds.

Returns `true`.

### :addcol(n: number, fill: number, ignore_OOB: boolean?): boolean

---

Inserts a new column at `n` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, prev_n]`. Otherwise, throws an assertion error if `n` is out of bounds.

Returns `true`.

### :clrcol(n: number, ignore_OOB: boolean?): boolean

---

Removes the row at `n` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, prev_n]`. Otherwise, throws an assertion error if `n` is out of bounds.

Returns `true`.

### :getsize(): {number}

---

Returns the size of `self`.

Internally, this is the same as accessing `_size` from the object itself. However, this method can guarantee that `self` is a valid `Matrix` object before returning it.

If it is guaranteed to be a `Matrix` object and performance is needed, accessing `_size` may be used instead. Be warned that internal names may be changed at any time, so use it at your own risk.

### :setsize(m: number, n: number, fill: number): boolean

---

Sets the size of `self` using `m` and `n` as the size.

The `fill` parameter is used for the new entries, defaults to `0`.

Returns `true`.

### :getentry(m: number, n: number): number

---

Returns the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

### :setentry(value: number, m: number, n: number): boolean

---

Sets the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

Returns `true`.

### :transpose(): Matrix

---

Performs matrix transpose operation onto `self`. Creates a new `Matrix` object to store the result.

Returns the `Matrix` object.

## Matrix - Metatable

### .__index()

---

Points back to the metatable for `Matrix` objects.

### .__metatable

---

Returns `Matrix`.

### .__add(a: Matrix, b: Matrix): Matrix

---

Performs matrix addition.

### .__sub(a: Matrix, b: Matrix): Matrix

---

Performs matrix subtraction.

### ._mul(a: Matrix | number, b: Matrix | number): Matrix

---

If either `a` or `b` (but not both) is a valid `number` type, performs scalar multiplication. Otherwise (both are `Matrix` objects), performs matrix multiplication.

## StaticMatrix - Methods

### :getsize(): {number}

---

Returns the size of `self`.

Internally, this is the same as accessing `_size` from the object itself. However, this method can guarantee that `self` is a valid `StaticMatrix` object before returning it.

If it is guaranteed to be a `Matrix` object and performance is needed, accessing `_size` may be used instead. Be warned that internal names may be changed at any time, so use it at your own risk.

### :getentry(m: number, n: number): number

---

Returns the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

### :setentry(value: number, m: number, n: number): boolean

---

Sets the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

Returns `true`.

### :transpose(): StaticMatrix

---

Performs matrix transpose operation onto `self`. Creates a new `StaticMatrix` object to store the result.

Returns the `StaticMatrix` object.

## StaticMatrix - Metatable

### .__index()

---

Points back to the metatable for `StaticMatrix` objects.

### .__metatable

---

Returns `StaticMatrix`.

### .__add(a: StaticMatrix, b: StaticMatrix): StaticMatrix

---

Performs matrix addition.

### .__sub(a: StaticMatrix, b: StaticMatrix): StaticMatrix

---

Performs matrix subtraction.

### .__mul(a: StaticMatrix | number, b: StaticMatrix | number): StaticMatrix

---

If either `a` or `b` (but not both) is a valid `number` type, performs scalar multiplication. Otherwise (both are `Matrix` objects), performs matrix multiplication.

# External Links

Here are a list of links that were used to make this module. Please feel free check them out if you find any of them interesting.

**Make sure that the links that you are clicking is a safe link.**

- Wikipedia:
 	- [Matrix](https://en.wikipedia.org/wiki/Matrix_(mathematics))
