| Attribute |
| --- |
| `opcol` |

## Description
Similarly to [`col`](Colour), the `opcol` attribute defines the colour of [options](Option). This colour also applies to the square brackets around each option.

Options' attributes apply to a series of options, so you define a series of colours. Project DIALOGUE used repeating lists to achieve this using commas to separate the different colours.

Take for example a series of four options. We define the colours as follows: `opcols="red,gold,blue"`. This means the first option will be red, the second gold and the third blue. The fourth is red again, as the list repeats. If there would be a fifth it would be gold, a sixth would be blue a potential seventh would be red again, etc. etc.

If we would define the colours as `opcols="red,blue"` the first option would be red, the second blue, the third red again and the fourth blue again. This technique assures that there will always be a colour defined for whatever number of options you use. If you want all options to have the same colour, just use one value!

Note that if you prefer a more direct way of colouring options, you can use an exclamation mark (!) before a single colour within an [option](Option) element to override that element's colour. Any options used below this element will still use the old colour definition.

## Accepted in
* [`collection`](Collection)
* [`dialogue`](Dialogue)
* [`option`](Option)
* [`wrap`](Wrap)
* [`instant`](Instant)

## Example
    <dialogue opcol="red,gold,blue">	
		<t>I am a text, leading up to some options.</t>
        <t>The option colours were defined in the dialogue element.</t>
        <option t="I am the first option">
            <t>The first option was red.</t>
        </option>
        <option t="I am the second option">
            <t>The second option was gold.</t>
        </option>
        <option t="I am the third option">
            <t>The third option was blue.</t>
        </option>
        <option t="I am the fourth option">
            <t>The fourth option was red again!</t>
        <option t="I am the fifth option" opcol="!green">
            <t>The fifth option was overwritten to be green!</t>
        </option>
	</dialogue>
