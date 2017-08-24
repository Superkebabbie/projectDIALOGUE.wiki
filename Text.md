| Tag |
| --- |
| `<t>` |

## Description

The text element, which is written as `\<t\>` for brevity's sake, is the foundation of the dialogue system. It contains the strings of text that the will dialogue consists of, and besides the [`option`](Option) element is the only element that produces text printed to the screen in-game. Dialogues could consist out of only text elements to create a simple monologue.

The [`delay`](Delay) is the amount of time in between each line of text. If you have a lot of lines with the same formatting in succession, the text element allows for a little trick to make writing all these lines easier. Lines separated by a new line (enter) will be interpreted as separate texts, and as such will be printed separately in periods separated by the delay. If you have a real large number of lines, you might want to enter paragraph. To support that, an empty line is ignored when generating command blocks, meaning you can use the space in your XML file but not have it show up in-game. See below for an example.

Texts may contain [selectors](https://minecraft.gamepedia.com/Commands#Target_selectors) (@p/@a/@r/@e/@s). These will behave in-game as if they were used in a `/say` command, they will match the names of the entities selected. Note that in most cases, @s will match the Tracker, the ender crystal keeping track of all the variables.

The text element supports all formatting through attributes (see [Colour] and [Style]), but if you need smaller scale formatting, Minecraft's [formatting codes](https://minecraft.gamepedia.com/Formatting_codes) are also supported. After using the section sign ([§](http://www.charbase.com/00a7-unicode-section-sign)) with one any of Minecraft support codes, the colour and/or style of the text after it will adopt those properties. Note that there is a small difference between this formatting and normal Minecraft formatting: using the reset code (§r) will reset the text's colour and style to whatever was defined before in the attributes, rather than plain white. Also note that formatting through formatting codes does not carry over between lines, so if you use a multi-line text element style it using attributes.

Also see the [`concat`](Concat) element for an alternative way of formatting parts of a line.

## Accepted attributes
* [`delay`](Delay)
* [`col`](Colour)
* [`style`](Style)
* [`opcol`]('Option Colour')
* [`opstyle`](Option Style)
* [`name`](Name)
* [`namecol`](Name Colour)
* [`namestyle`](Name Style)

## Accepted children
* None

## Example
    <t>I am some text!</t>
    <t col="red">I am some red text!</t>
    <t style="l">Text can be stylized</t>
    <t> 
    Multiline text is also fine
    Each line will be printed separately
    
    And empty whitelines are ignored!
    </t>
