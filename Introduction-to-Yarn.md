[Yarn](https://github.com/infiniteammoinc/Yarn) is a tool for building dialogue trees for your games and has been used in games such as [Night in the Woods](http://nightinthewoods.com/) and [Knights and Bikes](https://www.kickstarter.com/projects/foamsword/knights-and-bikes).

A Yarn dialogue tree consists of several nodes linked together.

## Nodes

A node consists of its header data and body data. Header data contains metadata such as the node's title while the body contains the dialogue for the node.

The following sample shows a node saved using Yarn. The lines above the ```---``` are the key/values of the header data. While the lines below ```---``` are the body data. The body data contains the dialogue for two characters A and B.

```
title: opening
color: green
---
A: Hey Morty, we're on Github!
B: Oh jeez Rick, I don't want to be a dialogue example!
===
```

## Branching to Nodes

**Note:** _Jarn does not currently support shortcut option syntax (->), this will be added in a later release._

Options can be present to the player for dialogue choices. These choices will then proceed to a new node in the Yarn dialogue tree.

The following example saved from Yarn presents two options to the player. The dualogue choice leads to the ```stay``` node, while the other proceeds to the ```leave``` node.

```
title: opening
color: green
---
A: Hey Morty, we're on Github!
B: Oh jeez Rick, I don't want to be a dialogue example!
[[Shut up Morty|stay]]
[[I'm bored|leave]]
===
title: stay
---
A: Shut up Morty, this is important.
===
title: leave
---
A: You're right, I'm bored.
===
```

Options do not require a label, e.g. ```[[stay]]]```

If only a single option is provided, this can be interpreted as a direct link to a node. This is useful if you want to break down your scene into parts.

## Commands

If you want to indicate to your game engine to execute something, you can use the commands syntax.

```
<<do something with player>>
```

## Variables

It's possible to set and check variables in Yarn.

```
<<set $gold to 1>>
A: Hello player! Do you have enough gold?
<<if $gold is 1>>
	A: Looks like you need more gold! (This will only appear if $gold is equal to 1.)
<<elseif $gold > 1>>
	A: Good work! (This will only appear if $gold is greater than 1.)
<<else>>
	A: Come back when you have some gold! (This will only appear if $gold is less than 1.)
<<endif>>
```

### Variable Types
Variables can have one of the following types;
* Strings (text)
* Numbers (floating-point numbers)
* Booleans (true or false)
* null (no value)

```
<<set $gold to 1>>
<<set $sanity to 1.5>>
<<set $playerName to "Bob">>
<<set $hasKey to false>>
<<set $secret to null>>
```

### Expressions
Expressions allow for more complex operations on variables. They can be used in assignment (set) operations or if operations. The following operators are current supported for expressions

* ```and```, ```&&```
* ```or```, ```||```
* ```>``` (greater than), ```<``` (less than), ```>=``` (greater than or equal to), ```<=``` (less than or equal to)
* ```==``` (equal to), ```!=``` (not equal to), ```is``` (equal to)
* ```+``` (add), ```-``` (subtract), ```*``` (multiply), ```/``` (divide), ```%``` (modulus)

```
<<set $gold to $silver * 10>>
<<if $gold >= 1000 + 10>>
	<<set $gold to 0>>
<<elseif $gold % 2 == 0 and $silver - 10 != 5>>
	<<set $gold to 1>>
<<endif>>
```

### Using variables in dialogue
Jarn includes support for inserting the values of variables into dialogue.

```
<<set $gold to 1>>
B: I currently have {{ $gold }} gold.
```