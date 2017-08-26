| Attribute |
| --- |
| `style` |

## Description
The `style` attribute defines a string of [formatting codes](https://minecraft.gamepedia.com/Formatting_codes#Formatting_codes) (_k_/_l_/_m_/_n_/_o_) to apply effects such as boldfonting and italics to text. For example, `style="lno"` would make the text bold, italic and underlined. Note that r is not supported, as resetting can be achieved by setting the style to an empty list (`""`).

The order in which you use formatting code is not important. Any sequence of letters is checked for the relevant formatting code and this style is applied. Note that the absence of characters also deactivates the corresponding property, so setting style to any string can be considered as resetting the previous one.

## Accepted in
* [`collection`](Collection)
* [`dialogue`](Dialogue)
* [`option`](Option)
* [`t`](Text)
* [`wrap`](Wrap)
* [`instant`](Instant)
* [`concat`](Concatenate)

## Example
    <dialogue>
        <t>I am printed in default white!</t>
        <t style="l">I am printed in bold letters!</t>
        <t style="mn">I am printed in underlined and striken out letters.</t>
        <t>I am back to normal white!</t>
    </dialogue>
