# General information about the Repository

This Repository is called DIE, an acronym for ***Dependency Injection Extravagant***. This repository is made as a series of utility modules made in the scripting language called [Luau](https://luau.org/). Hence, the `.luau` "file extension" of this repository's name.

DIE repository, WHAT wiki, and every modules within are all made and actively maintained by Abby (@EternalAbby).

Originally, this series was made for Abby's *personal coding practices*. There were never intentions of making any modules open-sourced as most of these utility modules are very simple in nature. As time went on, these modules felt abandoned without any uses outside of just those practices, none of the modules are shared with anyone nor were they used in that many game projects anyway. They were all pointless and would be left to rot on Abby's computer.

After some time, Abby needed to gain some experiences in working with open-source projects for the future. As such, Abby finally decided to give GitHub a shot and released them here.

> "I only hope that someone will find this repository useful to them someday." - Abby (@EternalAbby)

Every modules have a "bug" that is considered a "feature", where you can use module-specific functions and its variants from the objects themselves. It should be noted that it isn't recommended to use those functions from the objects to manipulate other objects due to [performance reasons](https://luau.org/performance#fast-method-calls).

# General information about the Wiki

This Wiki is called WHAT, an acronym for ***Wiki Have All Things***. It is made for the DIE repository and includes an in-depth information for every modules within the repository. Every modules are given their own wiki page, labeled with their module name, so that its content can be documented. Every wiki page follow a simple general layout:

- `What is this module?` section includes an introductory, motivation, and description of the module. At the end, it includes whether the module can be run in only Roblox Studio or pure Luau.
- `Author's note` section will include a short note from the author, which is Abby. It includes the main concepts needed to create the module.
- `Documentation` section is where the documentation for the module is located at. It includes every functions and its variants and are thoroughly documented.

Some wiki pages will deviate from this layout, but they will always include these.

This wiki also includes tutorials. They are created for users to get into using the modules. You can check it out the main [wiki page](https://github.com/EternalAbby/Dependency-Injection-Extravagant.luau/wiki/!-Tutorial).

# Facts!

These are facts about the repository as a whole. Every new facts are added at the top every time in no particular order.

- The origin of the repository's name is from the fact that DI (Dependency Injection) was so close to DIE that Abby thought it was funny to went with the *Extravagant* theme.
- The origin of the Wiki's name took inspiration from the repository's name itself to become another joke.
- DI is a programming style that is used a lot in almost every programming languages. It takes a lot of thoughts into making them as changing anything that isn't backward-compatible is absolutely devastating.
- `TypeCheck` module is a [portmanteau](https://en.wikipedia.org/wiki/Portmanteau) of the contemporary popular meme `vibe check` and the word `type`. It is also close to the word `type checker`.
- `Matrix` module is the successor of the `GridV1` module. This module was made to create matrices called `grids` which can be used to create games with voxel-like behaviors in them. Most of the source used during the creation of `Matrix` were originally from `GridV1`. A short documentation was also created for `GridV1`. Nowadays, `GridV1` will never see the light of day and is preserved on Abby's computer as a history.
- `ExMath` module is the successor of the `ExtendedMath` module. This module had the same purpose and similar functions as `ExMath` on version 1.0.0 with some minor changes to have more uses in a general use case. "Extended" wasn't the correct term to call the module as it didn't "extend" anything, rather it only added more math-related functions.
- The `Ex` prefix in `ExMath` module is just "Extra". That was a pun. "Extra" was a better term rather than "Extended".
- `Direct` module was created because of the amount of times where Abby had to be hacky so that parsing the full name string is not needed. This leaded to a lot of boilerplates, but it was worth it.
- `ComplexNumber` module is the first open-sourced module to be created by Abby and is the first module to be added into DIE.
- `ComplexNumber` module was Abby's excuse to learn complex numbers. It ended up becoming an opportunity and reinforced the basic concept of complex numbers for Abby.
- `ComplexNumber` module was Abby's excuse to use metatables in a real project for the first time. Although Abby already known how to use metatables, they were never needed in any of the projects by then.
- It is very simple to remove the module-specific functions, like constructors, from objects. For example, in `ComplexNumber` module, you can use a `ComplexNumber` object to create another `ComplexNumber` object. Currently, the metatables are structured similar to this simplified code sample:

```lua
-- An example code to construct a new object.

type Module_Object = {[string]: string}

local module = {}
module.__index = module

module.new = function(): Module_Object
	local new = {}
	new.foo = "bar"
	new.baz = "quux"
	return setmetatable(new, module)
end

module.get = function(self: Module_Object, key: string): string
	return rawget(self, key)
end
```

The problem arises from the fact that `setmetatable()` is setting the metatable of the `new` object into the `module`, which allows it to use *any* functions in the module. The simple fix is to separate both module-specific functions and object-specific functions apart. For the example code sample, it will be fixed into this:

```lua
-- An example code to construct a new object.
-- This example is fixed using a `meta` table.

type Module_Object = {[string]: string}

local meta = {}
meta.__index = meta

local module = {}

module.new = function(): Module_Object
	local new = {}
	new.foo = "bar"
	new.baz = "quux"
	return setmetatable(new, meta)
end

meta.get = function(self: Module_Object, key: string): string
	return rawget(self, key)
end
```

Abby: "I just realized with how I structured the code in the complex number module you could do the absolute cursed syntax of

```lua
local ComplexNumber = require(path.to.module)
local num1 = ComplexNumber.new(2, 3)
local num2 = ComplexNumber.new(5, 8)
local num3 = num1:raw_add(num2).new(11, 13)

print(num1) -- (7 + 11i)
print(num2) -- (5 + 8i)
print(num3) -- (11 + 13i)
```

" - 27/08/2025

Furthermore, Abby's reason to keep this is because it was funny. If it was unsafe then it will not be added. End of fact. NOTE: This was changed for DIE v1.4.0.

- On the release of the `Matrix` module, it almost had "cursed syntax" with the `.new()` constructor. This is due to the fact that parenthesis can be removed when calling a function with any amount of parameters in Luau and/or explicit type casting is needed to prevent type errors. Abby decided to split them up into 3 separate constructors so that this is no longer the case.

# Questions!

This section includes some questions about this repository that are answered by Abby (@EternalAbby)

## Why use anything from this repository?

That's the neat part! You don't have to!

Every modules made in this repository is only meant for utility purposes. If you don't need any of them in your projects, you don't have to use anything from here.

That said, modules are prioritized to be made such that they work in Roblox Studio, and not targeted towards pure Luau. If the wiki page for the module does specify that it can be used in pure Luau, you can be absolutely sure of that.

## What is the meaning of `vMAJOR.MINOR.PATCH` that is used for everything in this repository?

This repository uses [Semantic Versioning](https://semver.org/), a set of rules made for versioning.

My reasons behind this choice can also be found on the same [page](https://semver.org/#why-use-semantic-versioning).

Although there are times when I break this, it's still somewhat justifiable for the change. I do document the critical changes in the release notes.

## What do we expect in the future?

I cannot look into the future. That's very unfortunate!

Nevertheless, you can expect the quality (and quantity) of modules in this repository to increase over time! Imagine how much modules there will be if this continues on.

However, don't expect that there won't be any significant changes made to any of the modules. If there are any, I will make sure to document them in the release note.
