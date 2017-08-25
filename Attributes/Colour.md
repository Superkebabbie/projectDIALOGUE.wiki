| Attribute |
| --- |
| `col` |

## Description
The `col` attribute defines the colour of text contained in [text](Text) elements. It accepts any of Minecraft's colors, identified by their [technical names](https://minecraft.gamepedia.com/Formatting_codes#Color_codes).

Defaults to white.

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
        <t col="dark_red">I am printed in dark red!</t>
        <t col="gray">I am printed in gray.</t>
        <t>I am back to white!</t>
    </dialogue>
