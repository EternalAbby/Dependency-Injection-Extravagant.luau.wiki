# // DEPRECATED NOTICE \\\

There are better alternatives available that can perform similar, if not better job at handling runtime type checking. An example of such is the `t` module.

# Unstable Version Warning

This module is still in its unstable state, any future changes could cause impacting problems on existing code.

Due to the dependency of the `ComplexNumber` module, this module was made public during its development. Although this may be removed in the future in favor of typechecking within the module itself.

You have been warned.

# What is this module?

`TypeCheck` is a Luau module made for handling runtime **type checking**! It is inspired by another open-sourced Luau module, called `t`, which also handles runtime type checking.

In any computer language, assuring a type is correct can be a struggle for most people due to how complex a type may be. Because of this, typechecking can be a pain to get right and handled within your scripts, especially when the type can have many edge cases that you might not know about!

With this *open-sourced* module, it has already handled those type checking for you, all you have to do is to call the proper functions and apply type casting appropriately.

This module works for pure Luau.

# Author's note

Thank you for using the TypeCheck module!

This was originally made as a coding practice for typechecking.

~ TypeCheck module made by Abby (@EternalAbby)

# Documentation

As said from above, this module is still in an unstable version. Any functionalities are expected to change.

## Functions

These are functions that can be used by the user.

### .isString(candidate: string?): boolean

---

Returns `true` if `candidate` is a `string` primitive type.

### .isNumber(candidate: number?, allowSpecial: boolean?): boolean

---

Returns `true` if `candidate` is a valid `number` primitive type.

Optional `allowSpecial` parameter filters `math.huge`, and `nan`. By default, it is `false`.

### .isBoolean(candidate: boolean | nil, exclude_nil: boolean?): boolean

---

Returns `true` if `candidate` is a `boolean` primitive type.

Optional `exclude_nil` parameter filters `nil`. By default, it is `false`.

### .isTable(candidate: {[any]: any}): boolean

---

Returns `true` if `candidate` is a `table` primitive type.

### .isArray(candidate: {[number]: any}, ignore_PrerequisiteChecks: boolean?): boolean

---

Returns `true` if `candidate` is a `table` primitive type, and has only a index-value structure.

In other words, returns `true` if `candidate` is a valid `array`.

### .isDictionary(candidate: {[any]: any}, ignore_PrerequisiteChecks: boolean?): boolean

---

Returns `true` if `candidate` is a `table` primitive type.

Equivalent to using the `.isTable()` function.

### .isInstance(candidate: Object?, classname: string?): boolean

---

Returns `true` if `candidate` is an `Instance` type.

Optional `classname` parameter checks for matching `.ClassName` property of `candidate`.
