| Tag |
| --- |
| `<t>` |

## Description

The Text tag, which is written as \<t\> for brevity's sake, prints text to the minecraft chat. The text can be formatted using its parameters or it will take the default at its location. See also the [[wrap|Wrap]] tag.

## Accepted attributes
* delay
* opcol
* opstyle
* col
* style
* name
* namecol
* namestyle

## Accepted children
* None

## Example
    <t>I am some text!</t>
    <t col="red">I am some red text!>
    <t style="l">Text can be stylized>
    <t> 
    Multiline text is also fine
    Each line will be printed separately
    
    And empty whitelines are ignored!
    </t>
