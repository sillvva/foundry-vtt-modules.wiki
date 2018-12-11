## Table of Contents

* [Custom Chat Macros](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#custom-chat-macros)
  * [Actor Attributes](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#actor-attributes)
  * [User Input Prompts](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#user-input-prompts)
  * [Inline Dice Rolls and Math](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#inline-dice-rolls-and-math)
  * Examples:
    * [Eldritch Blast for a Hexblade](https://github.com/sillvva/foundry-vtt-modules/wiki/Macros#eldritch-blast-for-a-hexblade)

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

## Examples

### Eldritch Blast for a Hexblade

In this example, the attacks are identified as `atk1` and `atk2`. Those are checked for critical or fumble status to add a class to the attack rolls and to the critical details.

The user is prompted for whether any additional damage bonuses apply, including Hexblade's Curse and Hex. Hexblade's Curse has two values: the extra damage and the critical range. The critical range is used for determining the critical status of the attack rolls.

The damage rolls are surrounded in the blocks `<normaldamage>` and `<criticaldamage>` while the card itself has the class `damage-card`. What this does is gives the chat message a context menu allowing the application of the damage or healing to tokens. If the `<details>` block of the critical damage section is both present and open it will also apply the critical damage. If it is absent or closed, the critical damage will not apply. The critical `<details>` block will only be present if it has the `crit` class, which is applied if either `atk1` or `atk2` is critical.

```html
<div class="dnd5e chat-card damage-card">
  <div class="card-header">
    <details>
      <summary><a style="color: #A00; font-size: 1.25em;">Eldritch Blast</a></summary>
      <table style="margin: 2px 0px; border: 1px solid #333; width: 100%; border-spacing: 0; border-collapse: collapse; background-color: #DDD;">
        <tr><td colspan="2"><i>Evocation cantrip</i></td></tr>
        <tr>
          <td><strong>Casting Time</strong></td>
          <td>1 action</td>
        </tr>
        <tr>
          <td><strong>Range</strong></td>
          <td>120 feet</td>
        </tr>
        <tr>
          <td><strong>Components</strong></td>
          <td>V S</td>
        </tr>
        <tr>
          <td><strong>Duration</strong></td>
          <td>Instantaneous</td>
        </tr>
      </table>
    </details>
  </div>
  <div class="card-content">
    <p><strong>Attack:</strong> <span class="normal-roll @{atk1|crit|1|?{:Hexblade's Curse|2}} @{atk1|fumble|1}">[[@atk1:1d20+{{prof}}+{{cha.mod}}]]</span> | <span class="normal-roll @{atk2|crit|1|?{:Hexblade's Curse|2}} @{atk2|fumble|1}">[[@atk2:1d20+{{prof}}+{{cha.mod}}]]</span> vs AC</p>
    <normaldamage>
      <p><strong>Hit:</strong> [[1d10]] force damage</p>
      ?{[checkbox|]Damage Bonuses|Hexblade's Curse,<p><strong>Hexblade's Curse:</strong> {{prof}} necrotic damage</p>,19|Hex,<p><strong>Hex:</strong> [[1d6]] necrotic damage</p>}
    </normaldamage>
    <details class="normal-roll @{atk1|crit|1|?{:Hexblade's Curse|2}} @{atk2|crit|1|?{:Hexblade's Curse|2}}">
      <summary><a>Critical Hit</a></summary>
      <criticaldamage>
        <p>[[1d10]] force damage</p>
        ?{:Hex}
      </criticaldamage>
    </details>
  </div>
</div>
```