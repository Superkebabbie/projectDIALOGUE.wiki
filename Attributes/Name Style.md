| Attribute |
| --- |
| `namestyle` |

## Description
Just like [`style`](Style), but for the [name](Name) of the speaker that is shown before each line the speaker says. Defaults to no special formatting.

## Accepted in
* [`collection`](Collection)
* [`dialogue`](Dialogue)
* [`option`](Option)
* [`t`](Text)
* [`wrap`](Wrap)
* [`instant`](Instant)
* [`concat`](Concatenate)

## Example
    <dialogue name="Fancy Jane">
        <t namestyle="o">My name is in italics, but this text is not!</t>
    </dialogue>
