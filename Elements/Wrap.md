| Tag |
| --- |
| `wrap` |

## Description
Project DIALOGUE is heavily based on downward scoping properties, meaning that if you define for example the text colour in an element in the tree that same colour will be used everywhere 'below' that element. 'Below' in this case means all the elements contained within and the elements contained within those, etc. etc. However, elements that are not below this original element will use the old text colour. This allows you to easiliy define a section of actions that all use certain properties.

Most often, you can set properties such as colours and styles within any overarching element, but sometimes you do not have such an overarching element. That is when the `wrap` element can be used.

The wrap element does nothing but take most attributes and set those attributes, to be used then by the underlying elements.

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
    <dialogue>
        <t>I am in default white!</t>
        <wrap col="green">
            <t>I am green!</t>
            <t style="l">I am green and bold!</t>
            <t col="red>I am red!</t>
        </wrap>
    </dialogue>
