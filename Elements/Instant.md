| Tag |
| --- |
| `instant` |

## Description
The `instant` element contains a sequence of actions that you all want to happen at the same time. This is equivalent to using `delay="0"`, but in some cases is nicer to use to keep your XML file readable.

## Accepted attributes
* [`delay`](Delay)
* [`col`](Colour)
* [`style`](Style)
* [`opcol`](Option-Colour)
* [`opstyle`](Option-Style)
* [`name`](Name)
* [`namecol`](Name-Colour)
* [`namestyle`](Name-Style)

## Accepted children
* [`t`](Text)
* [`option`](Option)
* [`command`](Command)
* [`wrap`](Wrap)
* [`pause`](Pause)
* [`instant`](Instant)
* [`concat`](Concatenate)

## Example
    <dialogue name="Old Man">
        <t>It's dangerous to go alone, take this.</t>
        <instant>
            <command>/give @p minecraft:diamond_sword</command?
            <command>/give @p minecraft:shield</command>
            <command>/effect @p minecraft:instant_health 1 2 false</command>
        </instant>
    </dialogue>