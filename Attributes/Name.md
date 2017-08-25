| Attribute |
| --- |
| `name` |

## Description
The `name` defines the speaker's name, which is printed at the start of each of its lines so the player knows who is speaking. The name is printed in between square brackets to separate it from the rest of the text. It can be formatted using [`namecol`](Name-Colour) and [`namestyle`](Name-Style).

If you do not want the name to show before lines of text, simply set the name attribute to an empty string (`""`). This is also the default value. The empty name will not print the brackets around the name.

## Accepted in
* [`dialogue`](Dialogue)
* [`option`](Option)
* [`t`](Text)
* [`command`](Command)
* [`wrap`](Wrap)
* [`instant`](Instant)
* [`concat`](Concatenate)

## Example
    <dialogue name="Anonymous Micheal" namecol="gray" namestyle"o">
        <t>My name is gray and italic.</t>
        <t>It will print before each of these lines, so you don't have to keep typing it!</t>
        <t name="Definitely not Micheal">My name is different now.</t>
        <t name="">And now my name is gone!</t>
    </dialogue>
