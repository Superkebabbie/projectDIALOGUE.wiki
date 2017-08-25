| Attribute |
| --- |
| `namecol` |

## Description
Just like [`col`](Colour), but for the [name](Name) of the speaker that is shown before each line the speaker says. Defaults to white.

## Accepted in
* [`collection`](Collection)
* [`dialogue`](Dialogue)
* [`option`](Option)
* [`t`](Text)
* [`wrap`](Wrap)
* [`instant`](Instant)
* [`concat`](Concatenate)

## Example
    <dialogue name="Gold Joe">
        <t col="red" namecol="gold">The text of this line is red, but the name is shown is red!</t>
    </dialogue>
