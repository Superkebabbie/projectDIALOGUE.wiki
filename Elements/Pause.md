| Tag |
| --- |
| `pause` |

## Description
The pause element allows you to define an extra delay until the next action. The element must contain just a number, a number of in-game ticks. The next action is executed that number of ticks later than it usually would.

Note that the pause adds to the delay, so the period in between the last and next action is the delay plus the pause. In the example you can see how this combines a delay of 40 ticks (2 seconds) with a pause of 20 ticks, resulting in the actual period between the two lines being 60 ticks.

As a trick, pauses can be negative. The pause is then subtracted from the delay, which may even result in the next action being said before the last! This may have some unforeseen consequences however, so we recommend you only use this trick if you know what you're doing.

## Accepted attributes
* None

## Accepted children
* None

## Example
    <dialogue delay="40">
        <t>20 ticks is one second.</t>
        <t>Thus, this is said 2 seconds later.</t>
        <pause>20</pause>
        <t>This, however, is said 3 seconds later.</t>
    </dialogue>
