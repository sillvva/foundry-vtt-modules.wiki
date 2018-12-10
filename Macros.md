## Table of Contents

* [Custom Chat Macros](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#custom-chat-macros)
  * [Actor Attributes](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#actor-attributes)
  * [User Input Prompts](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#user-input-prompts)
  * [Inline Dice Rolls and Math](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#inline-dice-rolls-and-math)

## Custom Chat Macros

### Actor attributes

Chat macros support actor data and inline dice rolls.

Actor data can be included in a chat macro by enclosing one of the following attributes in a pair of double curly braces.

```
{{name}} is level {{level}}
```

* `ac`
* `acrobatics`
* `alignment`
* `animal-handling`
* `arcana`
* `athletics`
* `background`
* `cha.mod`
* `cha.save`
* `cha`
* `class1.level` - class# can be incremented as needed
* `class1.subclass` - class# can be incremented as needed
* `class1` - class# can be incremented as needed
* `con.mod`
* `con.save`
* `con`
* `condition-immunities`
* `currency.cp`
* `currency.gp`
* `currency.pp`
* `currency.sp`
* `damage-immunities`
* `damage-resistances`
* `damage-vulnerabilities`
* `deception`
* `dex.mod`
* `dex.save`
* `dex`
* `hd`
* `history`
* `hp.max`
* `hp`
* `init.mod`
* `init`
* `insight`
* `int.mod`
* `int.save`
* `int`
* `intimidation`
* `investigation`
* `languages`
* `level`
* `medicine`
* `name`
* `nature`
* `perception`
* `perception`
* `performance`
* `persuasion`
* `primary.max`
* `primary`
* `prof`
* `race`
* `religion`
* `secondary.max`
* `secondary`
* `senses`
* `size`
* `sleight-of-hand`
* `spell1.max` - spell# can be incremented as needed
* `spell1` - spell# can be incremented as needed
* `spellcasting`
* `spelldc`
* `stealth`
* `str.mod`
* `str.save`
* `str`
* `survival`
* `wis.mod`
* `wis.save`
* `wis`
* `xp.max`
* `xp`

### User Input Prompts

Parse a message for input requests. Prompt tags with the same query will only prompt once and use the same value each additional time the query is requested.

<caption>Text input example</caption>

```
// default value is an empty string if omitted
?{Query|default value (optional)}
```


<caption>Dropdown examples</caption>

```
?{Query|option 1,value 1|option 2,value 1|...}
?{[list]Query|option 1,value 1|option 2,value 1|...}
```

<caption>Radio button example</caption>

```
?{[radio]Query|option 1,value 1|option 2,value 1|...}
```

<caption>Checkbox examples</caption>

```
// A normal example. Returns a comma-separated list of selected options
?{[checkbox]Query|option 1,value 1|option 2,value 1|...}
// The delimiter that separates the selected options can be specified
?{[checkbox|+]Query|option 1,value 1|option 2,value 1|...}
// Or it can be removed
?{[checkbox|]Query|option 1,value 1|option 2,value 1|...}
```

<caption>Prompt options can have multiple values. When this happens, only the first value will be shown when selected. All values of selected options are stored and can be recalled in other places. See below</caption>

```
?{[checkbox]Query|option 1,value 1,value 2|option 2,value 1|...}
```

<caption>Repeating a query to get the same value multiple times</caption>

```
 // prompts for a dropdown input
?{Query|option 1,value 1|option 2,value 1|...}
 // identical query retrieves original response
?{Query}
```
<caption>Selected options can be referenced later. If the option was not selected, a blank string is returned instead.</caption>

```
?{:option 1} // first value of "option 1"
?{:option 1|1} // first value of "option 1"
?{:option 1|2} // second value of "option 1"
...
```

### Inline Dice Rolls and Math

Inline dice rolls are also supported. The math formula parser allows formats supported by [mathjs.org](http://mathjs.org/). Here are a few examples:

```
{{name}} sneak attacks for an additional [[<<ceil({{level}}/2)>>d6]] damage!
Output: Drugol sneak attacks for an additional 11 damage!
```

Inline dice rolls like this will have a tooltip on the roll to view the formula.

Alternatively, these formulas can be used in roll commands.

```
/roll <<ceil({{level}}/2)>>d6
Output: /roll 3d6
```

Here are a few more examples:

```
[[ceil(3d6 / 2) + 5]]
```

```
[[3d6+4]]
```

<caption>And math:</caption>

```
<<ceil(5/2)>>
```

<caption>And unit conversions:</caption>

```
<<10ft to m>>
```

<caption>**Note:** This does not work.</caption>

```
[[ceil(5/2)d6]]
```

<caption>This does:</caption>

```
[[<<ceil(5/2)>>d6]]
```

<caption>Roll results can be referenced again</caption>

```
// Create an identifier for a roll
[[@id:1d20]]
```
```
// Reference the roll to repeat the result
@{id}
// or
@{id|result}
```

<caption>Determine if the roll of a specific dice reference was critical</caption>

```
@{id|crit|dieRef|critRange}
// dieRef = the die reference #
// critRange = the critical range of the die roll
// example: (attack with bless)
[[@atk:1d20+1d4+5]]
// 1 (dieRef) = first die (1d20)
// 2 (dieRef) = second die (1d4)
@{atk|crit|1|20}
// If the first die result was 20, it returns: "crit"

// This is best used as an HTML class to add a style
// example: 
<span class="normal-roll @{atk1|crit|1|20}">[[@atk1:1d20+5]]</span>
// result if critical: <span class="normal-roll crit">25</span>
// result if not: <span class="normal-roll ">24</span>
```

<caption>Determine if the roll of a specific dice reference was a fumble</caption>

```
@{id|fumble|dieRef}
// dieRef = the die reference #
// example: (attack with bless)
[[@atk:1d20+1d4+5]]
// 1 (dieRef) = first die (1d20)
// 2 (dieRef) = second die (1d4)
@{atk|fumble|1}
// If the first die result was 1, it returns: "fumble"

// This is best used as an HTML class to add a style
// example: 
<span class="normal-roll @{atk1|fumble|1}">[[@atk1:1d20+5]]</span>
// result if fumble: <span class="normal-roll fumble">6</span>
// result if not: <span class="normal-roll ">12</span>
```