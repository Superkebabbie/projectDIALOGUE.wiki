| Attribute |
| --- |
| `num` |

## Description
Project DIALOGUE assigns each [dialogue](Dialogue) a unique number, by which it can be tracked in which dialogue is currently being interacted with. The `num` attribute allows you to manually define this number.

This attribute should only be used to apply some tricks, such as using multiple XML files in the same world or creating parallel dialogues (guides incoming!). Because you need to know each dialogue's number in order to activate it in-game, it might also be useful at some points to define the number yourself. We strongly recommend however you do not use this attribute if you do not need to.

The assigning of dialogue numbers is a straight-forward process: each new dialogue gets the number of the highest currently used number plus one. By default the first dialogue gets the number 1, counting upward as it goes. If you were to insert a higher number, it would start counting from there. If you insert a lower number, it would still continue counting from the highest one.

Note that MCEdit's second window prints a list mentioning which number is assigned to which dialogue.

## Accepted in
* [`dialogue`](Dialogue)

## Example
    <collection>
        <dialogue>
            <t>By default I will be assigned number 1.</t>
            <t>The next dialogue would receive number 2.</t>
        </dialogue>
        <dialogue num="3">
            <t>However, it is 3 now instead!</t>
        </dialogue>
    </collection>
