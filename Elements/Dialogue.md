| Tag |
| --- |
| `dialogue` |

## Description
The dialogue element defines a single dialogue sequence. The dialogue element is the core of the system, containing all the other elements - except [`collection`](Collection) and itself. This element is where every dialogue starts.

In general a dialogue can be seen as a sequence of actions that are executed one after another. A pause, of which the duration is defined by [delay](Delay), occurs between each action. At some points, you may like the player to make some form of choice. At this point they get a series of [options](Options). Clicking one of these will result in a certain reply from the speaker. This reply may give more options, resulting in what is known as the _dialogue tree_.

## Accepted attributes
* [`delay`](Delay)
* [`num`](Number)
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
    <dialogue name="Willem" namecol="green" opcol="red,blue">
        <t>I am Willem!</t>
        <option t="Slap him">
            <t>Ouchie!</t>
        </option>
        <option t="Walk away">
            <t>Hey come back!</t>
        </option>
        <t>Well, back to being alone...</t>
    </dialogue>
