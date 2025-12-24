# Tutorial: Getting Started with ComplexNumber

*Tags: [Beginner] [Luau] [Roblox Studio] [ComplexNumber]*

In this tutorial, we will be going over what you need to know about the `ComplexNumber` module.

## Prerequisite

- Basic understanding of complex numbers. For a quick start, [External Links](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau/wiki/ComplexNumber#external-links) will direct you to useful resources that were used to create this module and [Formulas](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau/wiki/ComplexNumber#formulas) for a list of formulas used in this module.
- Basic understanding of Luau.
- A Luau runtime environment.

## 0. Setting up the module

For this tutorial, the Luau runtime environment used throughout will be Roblox Studio, so the terminology will be for that game engine. Similar logic can be applied for other runtime environments.

If you haven't gotten the `ComplexNumber` module already, refer to the [Installation](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau?tab=readme-ov-file#instructions) section to install this module. Once you have your module, you can put it into a safe place so that you can access it easily. In this tutorial, the module will be placed in `ReplicatedStorage`.

## 1. Requiring the module

Create a file to begin executing code. Create a `Script` in `ServerScriptStorage`. For other runtimes, you can simply create a `.luau` file.

In the script, you will need to require the module like this:

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
```

This module does not have an initializer, so running this line will simply require the module.

## 2. Creating a ComplexNumber object

The `ComplexNumber` module has many constructors for many different input cases. We will be focusing on the `.new()` constructor as it is the most basic of them all. This constructor takes the components from the general form of complex numbers to create a `ComplexNumber` object, that is `real` and `complex`.

Let's create a `ComplexNumber` object with the value of (2 + 3𝒊).

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
local newComplex = ComplexNumber.new(2, 3)
```

You've created your first `ComplexNumber` object! From here, you have access to some functionality already.

## 3. Methods

You can use methods to perform operations on `self`, the `ComplexNumber` object that called the method. They're simple to use, just simply call the method from the object and you will get their results. Let's do the `:polar()` method. This method will return both the magnitude and the complex argument of `self`.

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
local newComplex = ComplexNumber.new(2, 3)

local r, phi = newComplex:polar()
print(r, phi) -- 3.605551275463989 0.982793723247329
```

Similar syntax are applied to other methods. As you can see, these are very simple to use. Try out other methods, a list of them can be found on the [Documentation](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau/wiki/ComplexNumber#methods).

With only 1 `ComplexNumber` object, we were able to perform some simple operations using methods. What about performing operations like addition and subtraction?

## 4. Basic math operations

For this, we would need to have 2 `ComplexNumber` objects.

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
local complex_1 = ComplexNumber.new(2, 3)
local complex_2 = ComplexNumber.new(5, 8)
```

`ComplexNumber` objects are like normal `number` primitive types in that you can simply use your traditional notations for the math operations. Here's an example with complex addition.

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
local complex_1 = ComplexNumber.new(2, 3)
local complex_2 = ComplexNumber.new(5, 8)

local result = complex_1 + complex_2
print(result) -- (7 + 11𝒊)
```

In fact, you can do this with every math notations that you want. It's all taken care for you by the module. Internally, this is thanks to metamethods where we can define syntax sugars for the objects.

## 5. Equality comparisons

Continuing on, we can perform comparisons with `ComplexNumber` objects. Let's do it on those complex numbers from the code snippet before.

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
local complex_1 = ComplexNumber.new(2, 3)
local complex_2 = ComplexNumber.new(5, 8)

local result = complex_1 < complex_2
print(result) -- true
```

The result is `true`. You may wonder why it has come to that decision. By this module's convention, we've calculated the magnitude of the objects and used that to compare each other. You can imagine it as the complex numbers representing vectors on a 2D plane, we've simply compared their distance with each other.

## 6. Raw methods

To reduce memory usage when creating these `ComplexNumber` objects, raw methods were created. If you have been messing around with the `ComplexNumber` objects so far, you can see that they don't change after the operations. That is because we want to preserve the components of the objects, so the module had created another `ComplexNumber` object to store the results.

Raw methods don't create new `ComplexNumber` objects, they directly modify `self` themselves. Let's use an example to compare their differences with the metamethod approach.

- Using the raw method approach:

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
local complex_1 = ComplexNumber.new(2, 3)
local complex_2 = ComplexNumber.new(5, 8)

print(complex_1) -- (2 + 3𝒊)
print(complex_2) -- (5 + 8𝒊)

local result = complex_1:raw_add(complex_2)

print(complex_1) -- (7 + 11𝒊)
print(complex_2) -- (5 + 8𝒊)
print(result) -- true
```

- Using the metamethod approach:

```lua
local ComplexNumber = require(path.to.module) -- game:GetService("ReplicatedStorage").ComplexNumber
local complex_1 = ComplexNumber.new(2, 3)
local complex_2 = ComplexNumber.new(5, 8)

print(complex_1) -- (2 + 3𝒊)
print(complex_2) -- (5 + 8𝒊)

local result = complex_1 + complex_2

print(complex_1) -- (2 + 3𝒊)
print(complex_2) -- (5 + 8𝒊)
print(result) -- (7 + 11𝒊)
```

As you can see, the raw method approach changes `complex_1` into the result after the operations and return `true` to indicate that the operation was successful, while the metamethod approach creates a new `ComplexNumber` object to store the result. Raw methods can also take in multiple arguments, so you can specify as much operands as you want, they will all be modified into `self`. This is unlike metamethods which would call their metamethod multiple times and return new `ComplexNumber` objects every time.

Both of these approaches have their strengths and weaknesses that make them powerful. For metamethods, if you want to preserve the values of the original `ComplexNumber` object, you can certainly use this approach. Otherwise, you should use raw methods to reduce memory usage from creating a new `ComplexNumber` object every time.

Raw methods have another advantage over metamethods in that they are much more flexible in how you can specify certain parameters. Take `:raw_tostring()` for example, you can specify the mode to create the formatted string.

## 7. Objects and their interactions

This module can understand 2 types of objects: `ComplexNumber` and `RawComplexNumber`. So far, we've been working with `ComplexNumber` objects, but what about `RawComplexNumber` objects? What are the differences between them?

Firstly, the most obvious difference is that there are no metamethods available for `RawComplexNumber` objects. This is because these objects are the "primitive form" of `ComplexNumber` objects. As such, these objects cannot activate the metamethods for basic math operations, but another `ComplexNumber` object can activate that functionality for them. There some exceptions to this for equality comparisons due to how Luau defined those metamethods. Unlike metamethods, raw methods can still accept `RawComplexNumber` objects as their operands.

Secondly, `RawComplexNumber` objects can be created with other keys available in them. This isn't entirely special to them as `ComplexNumber` objects may also be manually created with other keys in them. Although this is most definitely a bug. Nevertheless, there are more freedom when using `RawComplexNumber` objects than `ComplexNumber` objects in the case where other keys are needed for your program.

Thirdly, `ComplexNumber` objects are `RawComplexNumber` objects, but not the other way around. Internally, this is how they are filtered for raw methods and metamethods.

### 7.1 Interactions with number primitive types

---
Although this module is exclusively targeted towards making complex numbers, `number` primitive types are supported by the module so that there doesn't have to be a need to create `RawComplexNumber` objects manually for the functions to work.

Both raw methods and metamethods consider `number` primitive types as real numbers. That means the complex component is considered as 0.

### 7.2 Interactions with special number primitive types

---
Special numbers are `inf`, `-inf`, and `nan`.

`inf` and `-inf` are from `math.huge`. `nan` is from the expression `0/0`.

As of v1.0.0, these are not supported by the module, yet. Attempting to use them will raise an error. Similarly, if a `ComplexNumber` or a `RawComplexNumber` has a component with these special numbers, the module will also raise an error.

> This section will be rewritten support for those special numbers are added into the module.

## 8. Practice: Quiz with complex numbers

Now that you know how this module works. Let's take it into practice. We'll create a quiz that will test your knowledge on complex numbers.

For this section, we'll be using Roblox Studio to simulate user inputs. If your runtime does not have an equivalent to what the tutorial uses, it's okay to follow along as the tutorial will try to be general when explaining.

Let's create a `Script` called `Server_QuizHandler`. This will be used for server-sided handling. We'll place this into `ServerScriptService` - a service used to store server-sided `Script`s.

Then, create a `ScreenGui`. This is needed to show the guis on the clients. And a `TextBox` called `QuizAnswer`. This will be used to detect user inputs. Both of these will be under `StarterGui` - a service used to replicate guis onto the clients.

After that, create a `LocalScript` (or a `Script` with `.RunContext` set to `Client`) called `Client_QuizHandler`. This will be used for client-sided handling. We'll place this under the `ScreenGui` from above.

Finally, create a `RemoteEvent` called `QuizAnswer`. This will be used to send client data to the server. We'll place this in `ReplicatedStorage` - a service used to share objects between server and client.

> *Note: For simplicity's sake, the naming convention and file organization are used for ***demonstration purposes only***. You are free to have your own preferences and use a different name and have different file organization in your project.*

Let's take a moment off from following the tutorial. Now it's time for you to try it out for yourself! A reminder that we're trying to create a quiz that tests your complex number knowledge. You are allowed to add more to it if you need to!

When you're ready, you can check out the code snippets below. Explanations are provided.

We'll keep things simple for this practice. Let's assume that it is for PCs only, there are some rules to follow, and we use the `Output` to show our messages.

`ServerScriptService.Server_QuizHandler`

```lua
-- Initializes variables.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local quizEvent = ReplicatedStorage.QuizAnswer

-- Require ComplexNumber module.
local ComplexNumber = require(ReplicatedStorage.ComplexNumber)

-- Constant variables.
local MINIMUM_NUMBER = -10
local MAXIMUM_NUMBER = 10
local TOTAL_QUESTIONS = 5
local ATTEMPTS_PER_QUESTION = 3

-- A table for questions types.
-- It's formatted as a table with the operator as a string and the function reference.
local QUESTION_TYPES = {
	{"+", ComplexNumber.__add},
	{"-", ComplexNumber.__sub},
	{"*", ComplexNumber.__mul},
	{"/", ComplexNumber.__div}
}

print("Welcome to the Complex Number Quiz!")
print("Please write your answer in this format: <real_sign><real> <complex_sign> <complex>i")
print("For example for the answer of `negative two plus six i`: -2 + 6i")
print("Answers are rounded to the nearest decimal.")
print("Use the TextBox to provide your answer, once you have your answer, press Enter to submit.")
print()

-- Keeping track of these variables to display the result.
local current_question = 1
local correct, incorrect = 0, 0

while current_question <= TOTAL_QUESTIONS do
	-- Sets the attempt for the current question.
	local currentAttempt = ATTEMPTS_PER_QUESTION
	
	-- Picks a random question type and extract the content.
	local randType = math.random(1, #QUESTION_TYPES)
	local operator, func = table.unpack(QUESTION_TYPES[randType])
	
	-- Generates the 1st operand.
	local rand_real_1 = math.random(MINIMUM_NUMBER, MAXIMUM_NUMBER)
	local rand_complex_1 = math.random(MINIMUM_NUMBER, MAXIMUM_NUMBER)
	local rand_1 = ComplexNumber.newRaw(rand_real_1, rand_complex_1)
	
	-- Generates the 2nd operand.
	-- (This repeat until loop is used so that division by 0 is not possible.)
	local rand_real_2, rand_complex_2
	repeat
		rand_real_2 = math.random(MINIMUM_NUMBER, MAXIMUM_NUMBER)
		rand_complex_2 = math.random(MINIMUM_NUMBER, MAXIMUM_NUMBER)
	until operator ~= "/" or (rand_real_2 ~= 0 and rand_complex_2 ~= 0)
	local rand_2 = ComplexNumber.newRaw(rand_real_2, rand_complex_2)
	
	-- Perform the operation for the answer.
	-- Round the answer to the nearest decimal.
	-- Re-format the answer: replace "𝒊" with "i" and remove parentheses.
	local answer = func(rand_1, rand_2)
	answer.real = math.round(answer.real)
	answer.complex = math.round(answer.complex)
	answer = answer:raw_tostring("general"):gsub("𝒊", "i"):sub(2, -2)
	
	-- Format the question and store it into this variable so that it doesn't need to be recomputed.
	local question = ComplexNumber.raw_tostring(rand_1) .. " " .. operator .. " " .. ComplexNumber.raw_tostring(rand_2)
	
	while true do
		print("Question " .. current_question .. ":")
		print("What is the answer of the expression?")
		print(question)
		
		-- Awaits from the server for the client's response.
		local _, user_input = quizEvent.OnServerEvent:Wait()
		
		-- Checks the user's answer with the correct answer, adjust the variables, and display the results.
		if user_input == answer then
			print("Correct!")
			print()
			correct += 1
			break
			
		else
			currentAttempt -= 1
			print("Incorrect...")
			print("Current attempts left: " .. currentAttempt)
			print()
		end
		
		if currentAttempt == 0 then
			print("You've reached the maximum attempts you can do for this question!")
			print("Correct answer is: " .. answer)
			print()
			incorrect += 1
			break
		end
	end
	
	current_question += 1
end

-- Display the final result.
print("Your final result:")
print("Total questions: " .. TOTAL_QUESTIONS)
print("Correct answers: " .. correct)
print("Incorrect answers: " .. incorrect)
print("Your score: " .. correct / TOTAL_QUESTIONS * 100 .. "%")
```

`StarterGui.ScreenGui.Client_QuizHandler`

```lua
-- Initializes variables.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local quizEvent = ReplicatedStorage.QuizAnswer

-- Create a reference to the TextBox and disable clear text on focus.
local textBox = script.Parent.QuizAnswer
textBox.ClearTextOnFocus = false

-- Function to call from the event.
local function OnFocusLost(enterPressed: boolean): nil
	
	-- Only send the answer the client presses Enter.
	if enterPressed then
		print("Your answer is: " .. textBox.Text)
		quizEvent:FireServer(textBox.Text)
	end
	return nil
end

-- Connects the event listener.
textBox.FocusLost:Connect(OnFocusLost)
```

In this code snippet, we expect a lot of exceptions for simplicity's sake. The users must submit properly formatted inputs, they must round to the nearest decimals for complex divisions, and they have to use the `Output` to see the displayed results. Overall, this is good enough for a simple practice.

Whether your code is similar to the above or not does not matter. As long as you get the gist of it is what important to take away from this tutorial. You can always come back and use this as a foundation to improve or expand upon the original scope of this practice.

## 9. Final notes

Congratulations. You've completed this tutorial!

You should now have an understanding on how to use the `ComplexNumber` module for your projects. There are so much more you can use this module for that this tutorial cannot list them all.

Hopefully, you've found this tutorial helpful to you!
