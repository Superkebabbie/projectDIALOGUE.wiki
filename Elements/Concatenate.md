| Tag |
| --- |
| `concat` |

## Description
If you have a line that consists of parts that have their own formatting colours and/or style, the `concat` element allows you to define those parts of text separately using [text](Text) elements and then puts them together in a single line. This is an alternative to using Minecraft's formatting codes, as explained [here](Text).

The concatentate element has a unique attribute: [`sep`](Separator). This defines a string of text that is applied between each concatenated text. You can use this to e.g. insert spaces between the elements automatically. The separator adopts the colour and style properties of the concatenate element.

Note that text elements under the concatenate element no longer support the [`delay`](Delay), [`name`](Name), [`namecol`](Name-Colour) and [`namestyle`](Name-Style) attributes.

## Accepted attributes
* [`col`](Colour)
* [`style`](Style)
* [`name`](Name)
* [`namecol`](Name-Colour)
* [`namestyle`](Name-Style)
* [`sep`](Separator)

## Accepted children
* [`t`](Text)

## Example
    <concat sep=" ">
        <t col="red">In</t>
        <t col="gold">all</t>
        <t col="yellow">the</t>
        <t col="green">colours</t>
        <t col="blue">of</t>
        <t col="dark_blue">the</t>
        <t col="light_purple">rainbow!</t>
    </concat>
