| Attribute |
| --- |
| `opstyle` |

## Description
Similarly to [`style`](Style), the `opstyle` attribute defines the [style](Style) of [options](Option). This style also applies to the square brackets around each option.

As explained for the [option colour](Option-Colour), you define the properties of the options using a repeating list.

Note that if you prefer a more direct way of colouring options, you can use an exclamation mark (!) before a single style line within an [option](Option) element to override that element's style, just as with the [option colour](Option-Colour).

Note that the option colour and option style count independently. This means that if the two lists have different lengths they will cycle around their own lengths, leading to different combinations. This is shown in the example below.

## Accepted in
* [`collection`](Collection)
* [`dialogue`](Dialogue)
* [`option`](Option)
* [`wrap`](Wrap)
* [`instant`](Instant)

## Example
    <dialogue opcol="red,gold,blue" opstyle="l,">	
		<t>I am a text, leading up to some options.</t>
        <t>The option colour follows a three colour sequence.</t>
        <t>However, the styles have a two style sequence: first bold and then normal.</t>
        <option t="I am the first option">
            <t>The first option was red and bold</t>
        </option>
        <option t="I am the second option">
            <t>The second option was gold and not bold.</t>
        </option>
        <option t="I am the third option">
            <t>The third option was blue and bold.</t>
        </option>
        <option t="I am the fourth option">
            <t>The fourth option was red and not bold!</t>
        <option t="I am the fifth option">
            <t>The fifth option was gold and bold (that rhymed).</t>
        </option>
        <option t="I am the sixth option">
            <t>The sixth option was blue and not bold.</t>
        </option>
	</dialogue>
