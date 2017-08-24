| Tag |
| --- |
| `<t>` |

## Description

The Text tag, which is written as \<t\> for brevity's sake, is the foundation of the dialogue system. It contains the strings of text that will the dialogue consists of, and besides the [[`option`|Option]] element is the only element that produces text printed to the screen in-game.

## Accepted attributes
* delay
* col
* style
* opcol
* opstyle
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
