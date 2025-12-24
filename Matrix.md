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

Any methods and metamethods are excluded from this.

### number type

---

All usages of `number` as a parameter type cannot be `inf` or `nan`. A `number` type that aren't these special numbers are considered valid numbers.

It is recommended to avoid `inf` and `nan` in the entries of the objects.

### self

---

`self` refers to the object that called the method.

The syntax for calling a method is `self:method()`.

### SizeProperty type

---

This property is an array of numbers.

```lua
type SizeProperty = {[number]: number}
```

### FillParameter type

---

This property defines the `fill` parameter for most methods.

```lua
type FillParameter = number | {number}
```

### Matrix exclusive types

---

```lua
type Matrix_EntriesProperty = {[number]: {number}}
type Matrix_FillParameter = number | Matrix_EntriesProperty
type Matrix_Method -- contains every methods
type Matrix_Meta -- contains every metamethods, __index is pointed to Matrix_Method
```

### Matrix export type

---

This type is used to define `Matrix` objects. A valid `Matrix` object is defined to have the keys and value types listed in the type below.

```lua
export type Matrix = setmetatable<{
	_entries: Matrix_EntriesProperty,
	_size: SizeProperty
}, Matrix_Meta>
```

`Matrix` objects are 2D arrays. They can be accessed via `tbl[x][y]` or `Matrix:get_entry()` method, which may be safer to use. This object is created to be able to perform basic operations in math and resize operations. If resizing is not needed, `StaticMatrix` objects should be used instead for better memory management.

### StaticMatrix exclusive types

```lua
type StaticMatrix_EntriesProperty = {[number]: number}
type StaticMatrix_FillParameter = number | StaticMatrix_EntriesProperty
type StaticMatrix_Method
type StaticMatrix_Meta
```

### StaticMatrix

---

This type is used to define `StaticMatrix` objects. A valid `StaticMatrix` object is defined to have the keys and value types listed in the type below.

```lua
export type StaticMatrix = setmetatable<{
	_entries: StaticMatrix_EntriesProperty,
	_size: SizeProperty
}, typeof(static)>
```

`StaticMatrix` objects are 1D arrays, unlike `Matrix` objects which are 2D arrays. They can perform basic operations in math like `Matrix` objects, but are not able to perform resize operations. This is to allow better memory management for the users. If resizing is needed, `Matrix` objects should be used instead for that purpose.

### Tensor exclusive types

```lua
type Tensor_EntriesProperty = {Tensor_EntriesProperty | number}
type Tensor_FillParameter = number | Tensor_EntriesProperty
type Tensor_Method
type Tensor_Meta
```

### Tensor export type

```lua
export type Tensor = setmetatable<{
	entries: Tensor_EntriesProperty,
	size: SizeProperty
}, Tensor_Meta>
```

## Constructors

These are constructors that are defined within this module. These can be used to create `Matrix`, `StaticMatrix`, or `Tensor` objects.

### .newMatrix(fill: Matrix_FillParameter, m: number, n: number): Matrix

---

Creates a new `Matrix` object with `m` rows and `n` columns. Both `m` and `n` must be valid `number` types.

There are 3 behaviors for the `fill` property:

- If it is a `table` type: for each entry, refer to the corresponding index in the table.
- If it is a `number` type: uses that number for every entries.
- Otherwise: always assume that the value is `0`. This is the default value.

Returns the `Matrix` object.

### .newStatic(fill: StaticMatrix_FillParameter, m: number, n: number): StaticMatrix

---

Creates a new `StaticMatrix` object with `m` rows and `n` columns. Both `m` and `n` must be valid `number` types.

There are 3 behaviors for the `fill` property:

- If it is a `table` type: for each entry, refer to the corresponding index in the table.
- If it is a `number` type: uses that number for every entries.
- Otherwise: always assume that the value is `0`. This is the default value.

Returns the `StaticMatrix` object.

### .newTensor(fill: Tensor_FillParameter, ...: number): Tensor

---

Creates a `Tensor` object. For each number in `...` correspond to the length of an axis.

There are 3 behaviors for the `fill` property:

- If it is a `table` type: for each entry, refer to the corresponding index in the table.
- If it is a `number` type: uses that number for every entries.
- Otherwise: always assume that the value is `0`. This is the default value.

Returns the `Tensor` object.

As of v1.1.0, this object does not have any built-in functionality.

## Matrix - Methods

### :add_row(m: number, fill: FillParameter?, clamped: boolean?): nil

---

Inserts a new row at `m` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, m + 1]`. Otherwise, throws an assertion error if `m` is out of bounds.

### :clr_row(m: number, clamped: boolean?): nil

---

Removes the row at `m` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, m]`. Otherwise, throws an assertion error if `m` is out of bounds.

### :add_col(n: number, fill: number, clamped: boolean?): nil

---

Inserts a new column at `n` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, n + 1]`. Otherwise, throws an assertion error if `n` is out of bounds.

### :clr_col(n: number, clamped: boolean?): nil

---

Removes the row at `n` into every row of `self`.

This operation modifies `_entries` and `_size` in `self`.

By default, out of bounds checks are enabled. If enabled, out of bounds are considered legal, internally handled to be in `[0, n]`. Otherwise, throws an assertion error if `n` is out of bounds.

### :row_add(at: number, with: number): nil

---

Perform row **addition** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

Operation modifies `self` in-space.

### :row_sub(at: number, with: number): nil

---

Perform row **subtraction** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

This method is not part of the original elementary row operations. It is created for convenience.

Operation modifies `self` in-space.

### :row_mul(at: number, with: number): nil

---

Perform row **multiplication** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

Operation modifies `self` in-space.

### :row_fma(at: number, with: number): nil

---

Perform row **fused multiply-add** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

This method is not part of the original elementary row operations. It is created for convenience.

Operation modifies `self` in-space.

### :row_switch(at: number, with: number): nil

---

Perform row **switch** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

Operation modifies `self` in-space.

### :sq_diagonal(): Matrix

---

Computes the **diagonal** matrix of `self`. This method only works if `self` is a square matrix.

Returns a new `Matrix` object as the result.

### :sq_lower_triangular(): Matrix

---

Computes the **lower triangular** matrix of `self`. This method only works if `self` is a square matrix.

Returns a new `Matrix` object as the result.

### :sq_upper_triangular(): Matrix

---

Computes the **upper triangular** matrix of `self`. This method only works if `self` is a square matrix.

Returns a new `Matrix` object as the result.

### :trace(): number

---

Computes the trace of `self`. This method only works if `self` is a square matrix.

Returns a number as the result.

### :determinant(): number

---

Computes the determinant of `self`. This method only works if `self` is a square matrix.

Internally, this method is trivialized for matrix of size `n` less than 4. Other matrix sizes perform Gaussian Elimination to compute the result.

Returns a number as the result.

### :transpose(): Matrix

---

Computes the transpose matrix of `self`.

Returns a new `Matrix` object as the result.

### :get_size(): {number}

---

Returns the size of `self`.

Internally, this is the same as accessing `size` from the object itself. However, this method can guarantee that `self` is a valid `Matrix` object before returning it.

If it is guaranteed to be a `Matrix` object and performance is needed, accessing `size` may be used instead. Be warned that internal names may be changed at any time, so use it at your own risk.

### :set_size(m: number, n: number, fill: number?): nil

---

Sets the size of `self` to have `m` rows and `n` columns.

Default `fill` parameter is set to 0. No secondary `fill` parameter behavior option.

### :get_entry(m: number, n: number): number

---

Returns the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

### :set_entry(value: number, m: number, n: number): nil

---

Sets the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

## Matrix - Metatable

### .__index()

---

Points to an internal table for `Matrix` methods.

### .__metatable

---

Returns `"Matrix"`.

### .__add(a: Matrix, b: Matrix): Matrix

---

Performs matrix addition.

### .__sub(a: Matrix, b: Matrix): Matrix

---

Performs matrix subtraction.

### ._mul(a: Matrix | number, b: Matrix | number): Matrix

---

If either `a` or `b` (but never both) is a valid `number` type, performs scalar multiplication. Otherwise (both are `Matrix` objects), performs matrix multiplication.

## StaticMatrix - Methods

### :row_add(at: number, with: number): nil

---

Perform row **addition** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

Operation modifies `self` in-space.

### :row_sub(at: number, with: number): nil

---

Perform row **subtraction** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

This method is not part of the original elementary row operations. It is created for convenience.

Operation modifies `self` in-space.

### :row_mul(at: number, with: number): nil

---

Perform row **multiplication** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

Operation modifies `self` in-space.

### :row_fma(at: number, with: number): nil

---

Perform row **fused multiply-add** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

This method is not part of the original elementary row operations. It is created for convenience.

Operation modifies `self` in-space.

### :row_switch(at: number, with: number): nil

---

Perform row **switch** operation at row index `at` with row index `with`.

Syntax can be understood as: "Perform operation **at** row index **with** row index."

Operation modifies `self` in-space.

### :sq_diagonal(): StaticMatrix

---

Computes the **diagonal** matrix of `self`. This method only works if `self` is a square matrix.

Returns a new `StaticMatrix` object as the result.

### :sq_lower_triangular(): StaticMatrix

---

Computes the **lower triangular** matrix of `self`. This method only works if `self` is a square matrix.

Returns a new `StaticMatrix` object as the result.

### :sq_upper_triangular(): StaticMatrix

---

Computes the **upper triangular** matrix of `self`. This method only works if `self` is a square matrix.

Returns a new `StaticMatrix` object as the result.

### :trace(): number

---

Computes the trace of `self`. This method only works if `self` is a square matrix.

Returns a number as the result.

### :determinant(): number

---

Computes the determinant of `self`. This method only works if `self` is a square matrix.

Internally, this method is trivialized for matrix of size `n` less than 4. Other matrix sizes perform Gaussian Elimination to compute the result.

Returns a number as the result.

### :transpose(): StaticMatrix

---

Computes the transpose matrix of `self`.

Returns a new `StaticMatrix` object as the result.

### :get_size(): {number}

---

Returns the size of `self`.

Internally, this is the same as accessing `size` from the object itself. However, this method can guarantee that `self` is a valid `StaticMatrix` object before returning it.

If it is guaranteed to be a `StaticMatrix` object and performance is needed, accessing `size` may be used instead. Be warned that internal names may be changed at any time, so use it at your own risk.

### :get_entry(m: number, n: number): number

---

Returns the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

### :set_entry(value: number, m: number, n: number): nil

---

Sets the value at the entry using `m` and `n` as coordinates.

Both `m` and `n` must be valid numbers and cannot be out of bounds.

## StaticMatrix - Metatable

### .__index()

---

Points to an internal table for `StaticMatrix` methods.

### .__metatable

---

Returns `"StaticMatrix"`.

### .__add(a: StaticMatrix, b: StaticMatrix): StaticMatrix

---

Performs matrix addition.

### .__sub(a: StaticMatrix, b: StaticMatrix): StaticMatrix

---

Performs matrix subtraction.

### .__mul(a: StaticMatrix | number, b: StaticMatrix | number): StaticMatrix

---

If either `a` or `b` (but not both) is a valid `number` type, performs scalar multiplication. Otherwise (both are `StaticMatrix` objects), performs matrix multiplication.

## Tensor - Method

As of v1.1.0, there is none.

## Tensor - Metatable

### .__index()

---

Points to an internal table for `Tensor` methods.

### .__metatable

---

Returns `"Tensor"`.

# External Links

Here are a list of links that were used to make this module. Please feel free check them out if you find any of them interesting.

**Make sure that the links that you are clicking is a safe link.**

- Wikipedia:
 	- [Matrix](https://en.wikipedia.org/wiki/Matrix_(mathematics))
 	- [Elementary matrix](https://en.wikipedia.org/wiki/Elementary_matrix)
 	- [Row echelon form](https://en.wikipedia.org/wiki/Row_echelon_form)
 	- [Identity matrix](https://en.wikipedia.org/wiki/Identity_matrix)
- GraphOE:
 	- [Determinant using Gaussian Elimination](https://graphoe.com/resources/numerical-methods/linear-system/gauss-elimination-determinant)
