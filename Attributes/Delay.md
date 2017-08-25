| Attribute |
| --- |
| `delay` |

## Description
The delay attribute defines the time between the current action and the next one. This amount of time is applied between each [line of text](Text) and [command](Command).

The delay should be defined as a positive and whole number of in-game ticks. 20 ticks equal a second.

Use the delay to give your speaker a nice tempo. Depending on the length of your average line, make sure to not make it too fast nor too slow.

Defaults to 40 ticks.

## Accepted in
* [`collection`](Collection)
* [`dialogue`](Dialogue)
* [`option`](Option)
* [`t`](Text)
* [`command`](Command)
* [`wrap`](Wrap)

## Example
    <dialogue delay="20">
        <t>I use delay 20, which equals a second.</t>
        <wrap delay="40">
            <t>Now the delay is updated to 2 seconds.</t>
            <t>This line takes another 2 seconds.</t>
        <wrap>
        <t>Now the delay is 1 second again.</t>
    </dialogue>



