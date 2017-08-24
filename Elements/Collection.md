| Tag |
| --- |
| `collection` |

## Description
The collection is the top element of any XML-file used with project DIALOGUE. It contains all the dialogue elements of the world.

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
* [`dialogue`](Dialogue)

## Example
    <collection>
        <dialogue>
            <t>Hello world!</t>
        </dialogue>
        <dialogue>
            <t>Everything goes below here.</t>
            <t>The collection element only keeps the dialogue elements together!</t>
        </dialogue>
    </collection>
