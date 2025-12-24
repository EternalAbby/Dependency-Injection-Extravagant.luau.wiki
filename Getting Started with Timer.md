# Tutorial: Getting Started with Timer

*Tags: [Beginner] [Luau] [Roblox Studio] [Timer]*

In this tutorial, we will be going over what you need to know about the `Timer` module. We'll start from creating your first `Timer` object to using it to create a simple cooldown timer for handling requests.

## Prerequisite

- Basic understanding of Luau.
- A Luau runtime environment.

## 0. Setting up the module

For this tutorial, the Luau runtime environment used throughout will be Roblox Studio, so the terminology will be for that game engine. Similar logic can be applied for other runtime environments.

If you haven't gotten the `Timer` module already, refer to the [Installation](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau?tab=readme-ov-file#instructions) section to install this module. Once you have your module, you can put it into a safe place so that you can access it easily. In this tutorial, the module will be placed in `ReplicatedStorage`.

## 1. Requiring the module

Create a file to begin executing code. Create a `Script` in `ServerScriptStorage`. For other runtimes, you can simply create a `.luau` file.

In the script, you will need to require the module like this:

```lua
local Timer = require(path.to.module) -- game:GetService("ReplicatedStorage").Timer
```

This module does not have an initializer, so running this line will simply require the module.

## 2. Creating a Timer object

The `Timer` module has 1 constructor called `.new()`. This constructor takes in 2 parameters, `duration` as a positive number and `id` as a number or a string. There's an optional `protected` parameter, which protects the `Timer` object from being removed by the module. In this tutorial, we will assume that false-positive removal is not a possible case.

Since there are no default parameters to this constructor, you have to pass in them manually. This is to reduce any ambiguity when handling `Timer` objects.

Let's create a `Timer` object with a duration of `5` and call it `myTimer` (by setting the id). Then, we store it into a variable called `myTimer`.

```lua
local Timer = require(path.to.module) -- game:GetService("ReplicatedStorage").Timer
local myTimer = Timer.new("myTimer", 5)
```

You've created your first `Timer` object!

## 3. Starting a Timer object

After creating the `Timer` object, you would need to know how to change between states for it.

At first, the `Timer` object is in its `Inactive` state, meaning that it isn't running. To start the object, you can call the `:Start()` method.

```lua
local Timer = require(path.to.module) -- game:GetService("ReplicatedStorage").Timer
local myTimer = Timer.new("myTimer", 5)
myTimer:Start()
```

After calling this method, you may not notice any changes. That is because this module does not constantly update the object every frame!

What you've done is set the `Timer` into its `Active` state, but you cannot observe the changes you've made right now. To see whether the object is in its `Active` state, you can call the `:IsActive()` method. This method returns `true` if it's in its `Active` state, otherwise returns `false`.

Let's check how the `Timer` object changes its state. Add 2 calls to `:IsActive()` in your code, one before calling `:Start()` and one after it.

```lua
local Timer = require(path.to.module) -- game:GetService("ReplicatedStorage").Timer
local myTimer = Timer.new("myTimer", 5)

local prev_state = myTimer:IsActive()
print(prev_state) -- Expected output: false

myTimer:Start()

local curr_state = myTimer:IsActive()
print(curr_state) -- Expected output: true
```

You should see the expected output coming from these lines. If you're not receiving a `true` for the 2nd call, it's possible that there was a long pause between `:Start()` and `:IsActive()` that took up 5 seconds.

## 4. Changing Timer states

Now that you know how the `:Start()` method works, you can try out other similar methods: `:Stop()`, `:Pause()`, and `:Resume()`. These methods are called simulation methods.

Similar to the `:IsActive()` method, there are `:IsInactive()` and `:IsPaused()` methods. These can be used to check the Timer state of the `Timer` object.

Try them out by yourself! Or you can use the code snippet below and see the results. The code snippet already has multi-line comments ready for you, you can toggle it by adding and removing `[[`.

```lua
local Timer = require(path.to.module) -- game:GetService("ReplicatedStorage").Timer
local myTimer = Timer.new("myTimer", 5)

--[[
	This is how a multi-line comment looks like.
	Notice how it starts and ends.
]]

--
print("-- Initial State --")
print(`Timer is active: {myTimer:IsActive()}`)
print(`Timer is inactive: {myTimer:IsInactive()}`)
print(`Timer is paused: {myTimer:IsPaused()}`)
print()
--]]

--
print("-- Starting Timer --")
print(`Operation status: {myTimer:Start()}`)
print(`Timer is active: {myTimer:IsActive()}`)
print(`Timer is inactive: {myTimer:IsInactive()}`)
print(`Timer is paused: {myTimer:IsPaused()}`)
print()
--]]

--
print("-- Pausing Timer --")
print(`Operation status: {myTimer:Pause()}`)
print(`Timer is active: {myTimer:IsActive()}`)
print(`Timer is inactive: {myTimer:IsInactive()}`)
print(`Timer is paused: {myTimer:IsPaused()}`)
print()
--]]

--
print("-- Resuming Timer --")
print(`Operation status: {myTimer:Resume()}`)
print(`Timer is active: {myTimer:IsActive()}`)
print(`Timer is inactive: {myTimer:IsInactive()}`)
print(`Timer is paused: {myTimer:IsPaused()}`)
print()
--]]

--
print("-- Stopping Timer --")
print(`Operation status: {myTimer:Stop()}`)
print(`Timer is active: {myTimer:IsActive()}`)
print(`Timer is inactive: {myTimer:IsInactive()}`)
print()
--]]
```

If you've finished trying out the code snippet above, you can continue to see the explanations.

As you may have already guessed, there are more than just 2 Timer states. In fact, there are 4 Timer states for a `Timer` object. They are `Inactive`, `Active`, `Paused`, and `Unknown`. You only need to keep track of the first three Timer states. For more information about each Timer state, you can refer to the [Documentation](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau/wiki/Timer#timer-states).

Now, you may have already noticed that we've put the simulation methods into the `print()` calls. In the original code snippet, all of them return `true`. However, have you noticed how commenting out the block for `:Pause()` causes `:Resume()` to return `false`?

What you just saw was a boolean flag that gets returned from simulation methods. They determine whether the operation was successful. Looking back at `:Resume()`, the `Timer` wasn't in its `Paused` state, so `:Resume()` *successfully* failed.

These simulation methods are considered successful failed operations when no errors occur. Errors only happen when the types are incorrect, at which point it is completely failed operations.

## 5. Other functions and methods

Moving on from Timer states and simulation methods, we have other functions that are in the form of quality of life. These are getter and setter methods, and functions in the module.

Their functionality and purpose are self-explanatory. You can find their descriptions on the [Documentation](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau/wiki/Timer).

In short, these help create safer code and are useful for validations.

## 6. Practice: Simulating a Timer object

With the knowledge of Timer states, you can now start simulating a `Timer` object! Let's simulate a cooldown timer to requesting a purchase for an item.

For this section, we'll be using Roblox Studio to simulate user inputs. If your runtime does not have an equivalent to what the tutorial uses, it's okay to follow along as the tutorial will try to be general when explaining.

Let's create a `Script` called `Server_Shop`. This will be used for server-sided handling. We'll place this into `ServerScriptService` - a service used to store server-sided `Script`s.

Then, create a `ScreenGui`. This is needed to show the guis on the clients. And a `TextButton` called `Request_Purchase`. This will be used to detect user inputs. Both of these will be under `StarterGui` - a service used to replicate guis onto the clients.

After that, create a `LocalScript` (or a `Script` with `.RunContext` set to `Client`) called `Client_Shop`. This will be used for client-sided handling. We'll place this under the `ScreenGui` from above.

Finally, create a `RemoteEvent` called `Request_Purchase`. This will be used to send client data to the server. We'll place this in `ReplicatedStorage` - a service used to share objects between server and client.

> *Note: For simplicity's sake, the naming convention and file organization are used for ***demonstration purposes only***. You are free to have your own preferences and use a different name and have different file organization in your project.*

Let's take a moment off from following the tutorial. Now it's time for you to try it out for yourself! A reminder that we're trying to create a cooldown to the user's purchases. You are allowed to add more to it if you need to!

When you're ready, you can check out the code snippets below. Explanations are provided.

`ServerScriptService.Server_Shop`

```lua
-- Creating a variable to hold the reference to `ReplicatedStorage`.
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- A variable to the `Request_Purchase` RemoteEvent.
local purchaseEvent = ReplicatedStorage.Request_Purchase

-- Require `Timer` module from ReplicatedStorage.
local Timer = require(ReplicatedStorage.Timer)

-- Create a `Timer` object called `PurchaseCooldown`.
local cooldownTimer = Timer.new("PurchaseCooldown", 5, true)

-- Callback function for when the RemoteEvent fires.
local function OnPurchaseRequest(player: Player): nil
	
	-- If the cooldownTimer is still active, that means the client recently purchased at the Shop.
	local recentlyPurchased = cooldownTimer:IsActive()
	
	-- We'll check for when the client recently purchased or not and we print the result.
	if recentlyPurchased then
		
		-- Gets the current time remaining of the Timer.
		local cooldownRemaining = cooldownTimer:GetCurrentTime()
		
		-- Prints the result.
		print("You've recently made your purchase! Try again later in " .. string.format("%.2f", cooldownRemaining) .. " seconds!")
		
	else
		
		-- Simulate starting the Timer.
		cooldownTimer:Start()
		
		-- Prints the result.
		print("You've successfully made a purchase at the Shop! Thank you for purchasing!")
	end
	
	return nil
end

-- Connects to the event listener.
purchaseEvent.OnServerEvent:Connect(OnPurchaseRequest)
```

`StarterGui.ScreenGui.Client_Shop`

```lua
-- Creating a variable to hold the reference to `ReplicatedStorage`.
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- A variable to the `Request_Purchase` RemoteEvent.
local purchaseEvent = ReplicatedStorage.Request_Purchase

-- A variable to the `Request_Purchase` TextButton.
local purchaseButton = script.Parent.Request_Purchase

-- Function to call when the button is activated.
local function OnActivated(): nil
	
	-- Fire to the server to request purchase to the Shop.
	purchaseEvent:FireServer()
	
	return nil
end

-- Connects to the event listener.
purchaseButton.Activated:Connect(OnActivated)
```

In this code snippet, we expect to see the 2nd `print()` after 5 or more seconds since the last purchase, and the 1st `print()` every other times.

Whether your code is similar to the above or not does not matter. As long as you get the gist of it is what important to take away from this tutorial.

## 7. Final notes

Congratulations. You've completed this tutorial!

You should now have an understanding on how to use the `Timer` module for your projects. There are so much more you can use this module for that this tutorial cannot list them all.

Hopefully, you've found this tutorial helpful to you!
