# What is this module?

`Timer` module is a Luau module made for an environment with only the [standard library](https://luau.org/library) is available. This module allows the user to create and simulate a timer without any further implementation needed! Although with some limitations in mind.

It is purposely created with only the standard library from Luau in mind. As such, it does not have an equivalent to the [task.wait()](https://create.roblox.com/docs/reference/engine/libraries/task#wait) function nor the [RunService](https://create.roblox.com/docs/reference/engine/classes/RunService) class available, unlike its Roblox variant. These are very useful as they are able to accurately keep track of the time per frame in the `Roblox Studio` game engine.

Thankfully, even with such limiting factors, it is still possible to simulate them by using the built-in `os.clock()` function (included in the standard library.) By performing simple math, we are able to calculate and keep track of the time without the use of those aforementioned functions. That is how this module is made possible.

*Note: Despite having a solution to this challenge, this module is still very limited in what it can do and what could be added upon, because of the fact that there aren't many available functions to make use of. As such, a variant made for `Roblox Studio` might be created to allow more diverse functionality to the module.*

This module works for pure Luau.

# Author's note

Thank you for using the **Timer** module!

This module was originally made as a coding challenge to create a Luau module using only the standard library.

~ Timer module made by Abby (@EternalAbby)

# Documentation

This module is limited in functionality due to constraints from only using the standard library of Luau. As a result, a variant made for `Roblox Studio` may be created.

## Definitions

These are definitions that are used throughout the module and this documentation.

### self

---

For methods, this refers to the `Timer` object that called the method.

Similar to `ComplexNumber` objects, `Timer` objects allow usage of the module's functions and not limited to only the object's methods. However, it is recommended not to use such syntax for another `Timer` object. Refer to [this link for performance reasons](https://luau.org/performance#fast-method-calls).

### Timer states

---

There are 4 states that a `Timer` object can be in: active, inactive, and paused. These are not denoted in the object itself, but through their values. As such, it is important not to write to these values as doing so might cause unexpected behavior.

1. Inactive: Initially, this is the state of the `Timer` object after being created from the `.new()` constructor. When the `:Stop()` method is successfully used, the `Timer` object is set to this state. Internally, this state is recognized when the start time, stop time, and pause time are all set to -1 (not set).
2. Active: This state is used when the `:Start()` or `:Resume()` method is successfully used. Internally, this state is recognized when the start time and stop time is set and the active property is true.
3. Paused: This state is used when the `:Pause()` method is used. Internally, this state is recognized when the start time, stop time, and pause time is set and the active property is false.
4. Unknown: This state is used when the `Timer` object is "broken". Internally, this state is recognized when a property is set incorrectly, typically via manual write and not from the module itself. As long as `_id` and `_duration` are specified correctly, calling `:Start()` will reset the `Timer` object if it is not set to active. Otherwise, call `:Stop()` then `:Start()`. It is important to note that this state should be avoided at all costs.

### TimerId type

---

A type for the `_id` key in a `Timer` object.

```lua
type TimerId = string | number
```

### TimerStorage type

---

A type for storing `Timer` objects internally.

```lua
type TimerStorage = {[TimerId]: Timer}
```

### Timer export type

---

A valid `Timer` *object* is a valid `Timer` *type*. These objects can be created by the `.new()` constructor.

A valid `Timer` *type* is a `table` primitive type with the following keys and their corresponding types.

```lua
export type Timer = setmetatable<{
	_duration: number,
	_startTime: number,
	_stopTime: number,
	_pauseTime: number,
	_isActive: boolean,
	_id: TimerId,
	_protected: boolean
}, typeof(module)>
```

*Note: As of v1.0.0, these keys can be written to by the user. These keys are only meant to be **read only**, meaning they are not meant to be manually modified. Manually modifying these properties may cause unexpected results with the simulation of the `Timer` object, resulting in its `Unknown` state.*

## Constructors

### .new(id: TimerId, duration: number, protected: boolean?): Timer

---

Creates a new `Timer` object with the specified `duration` and `id` parameters.

These parameters must be specified as there are no default values for them. `duration` must be a positive number (excluding special numbers).

If a `Timer` object with the specified `id` already exists, the module will throw an assertion error.

An optional `protected` parameter which makes the new `Timer` object protected. Protected `Timer` objects cannot be removed by the module.

Returns the new `Timer` object. If failed, throws an assertion error.

## Functions

### .remove(id: TimerId): boolean

---

Removes the `Timer` object stored within the module by using the `id` parameter. If `id` is an incorrect type, throws an assertion error.

Returns a boolean to determine whether there was a `Timer` object to remove.

### .getTimer(id: TimerId): Timer?

---

Attempts to get the `Timer` object by using the `id` parameter. If `id` is an incorrect type, throws an assertion error.

Returns the `Timer` object if found.

### .hasTimer(id: TimerId): boolean

---

Checks whether there is a `Timer` object with the specified `id`.

Returns the boolean to determine the validation.

### .isTimer(candidate: Timer): boolean

---

Checks whether the `candidate` is a valid `Timer` object.

This function checks for the `Timer` object in the internal storage.

Returns a boolean to determine the validation.

## Methods

### :Start(): boolean

---

Simulates starting the `Timer` object, `self`.

This operation only works if `self` isn't in the `Active` state.

When called, this operation sets the start time and stop time for `self`, and set it to be active, essentially changing it to the `Active` state.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns `true` if the operation was successful. If the `Timer` was in the `Active` state, returns `false`.

In any case, this method should reset the `Timer` object to a safe state (`Active` state), even if the `Timer` object is in the `Unknown` state.

### :Resume(): boolean

---

Simulates resuming the `Timer` object, `self`.

This operation only works if `self` is in the `Paused` state.

When called, this operation sets the stop time using the pause time for `self`, essentially changing it to the `Active` state.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns `true` if the operation was successful. If the `Timer` was in the `Active` state, returns `false`.

### :Pause(): boolean

---

Simulates pausing the `Timer` object, `self`.

This operation only works if `self` is in the `Active` state.

When called, this operation sets the pause time for `self` and changes it to be not active, essentially changing it to the `Paused` state.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns `true` if the operation was successful. If the `Timer` was in the `Paused` state or `Inactive` state, returns `false`.

### :Stop(): boolean

---

Simulates stopping the `Timer` object, `self`.

This operation only works if `self` is in the `Active` state.

When called, this operation sets every properties of `self` to the default values, essentially changing it the `Inactive` state.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns `true` if the operation was successful. If the `Timer` was in the `Inactive` state, returns `false`.

### :GetCurrentTime(): number

---

Computes the amount of time remaining using math.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns the result.

### :SetDuration(seconds: number): boolean

---

Sets the duration of `self` to the `seconds` parameter. `seconds` must not be a special number.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns `true`.

### :IsActive(): boolean

---

Checks whether `self` is in its `Active` state.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns a boolean as the result.

### :IsInactive(): boolean

---

Checks whether `self` is in its `Inactive` state.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns a boolean as the result.

### :IsPaused(): boolean

---

Checks whether `self` is in its `Paused` state.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns a boolean as the result.

## Metamethods

### .__index()

---

Points back to the module. **This feature is not a bug.**

### .__newindex(self: Timer, key: any, value: any): nil

---

Throws an error.

### .__metatable

---

Returns `"Timer"`.

## Deprecated/Removed

### :isRunning(): boolean

---

> Removed: As of v1.1.0, it is replaced by `:IsActive()` due to it having a better name. There was also an error in the description which is fixed in the new method.

Checks whether `self` is running.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns `true`.

### :isEnded(): boolean

---

> Removed: As of v1.1.0, it is replaced by `:IsInactive()` due to it having a better name. There was also an error in the description which is fixed in the new method.

Checks whether `self` has ended.

If `self` is not a valid `Timer` object, throws an assertion error.

Returns `true`.
