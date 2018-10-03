| Tag |
| --- |
| `option` |

## Description
The `option` element is what makes project DIALOGUE not be project MONOLOGUE. It defines a clickable button for the players to interact with your speakers, and everything contained within the option element is the action that result from the player selecting the reply.

You define a series of options by placing them together, without other elements in between. All options grouped together this way are shown to the player at the same time. 

Note that you can also very well have a single option. The dialogue system waits for the player to select an option before doing anything else, so in the case of a single option it can serve as a simple confirmation action, like a notification wanting you to press "ok" before continuing.

The option element is unique in the fact that it has a required attribute: `t`. This attribute defines the text that the player can click. This text appears between square brackets, in the colour and style defined by [`opcol`](Option-Colour) and [`opstyle`](Option-Style) resp. This `t` attribute is not the same as the element [`t`](Text), but was designed to work similarly.

The text in the `t` attribute also supports [formatting codes](https://minecraft.gamepedia.com/Formatting_codes) for small scale formatting. This is the only way to format parts of the texts in the option rather than the whole thing. Note that the brackets will always use the [option colour](Option-Colour) and [style](Option-Style)

Any actions that follow a series of options will occur after any of the options above has been completed. They happen independently of which option was chosen.

As mentioned before, options draw their colour and style from `opcol` and `opstyle` attributes. However, if you want to override the colour or style for that one option specifically (so no downward scoping), you can use an exclamation point (`!`) at the start of the attribute. Then the attribute will only apply to that option. See below for an example.

## Accepted attributes
* `t` (Required, see above)
* [`delay`](Delay)
* [`col`](Colour)
* [`style`](Style)
* [`opcol`](Option-Colour)
* [`opstyle`](Option-Style)
* [`name`](Name)
* [`namecol`](Name-Colour)
* [`namestyle`](Name-Style)

## Accepted children
* [`t`](Text)
* [`option`](Option)
* [`command`](Command)
* [`wrap`](Wrap)
* [`pause`](Pause)
* [`instant`](Instant)
* [`concat`](Concatenate)

## Example
    <dialogue opcol="red,gold,blue">	
		<t>I am a text, leading up to some options.</t>
        <option t="I am the first option">
            <t>I am the reply to the first option!</t>
        </option>
        <option t="I am the §lsecond §roption">
            <t>The word "second" was bold in the option above.</t>
        </option>
        <option t="I am the third option">
            <t>I am the reply to the third option.</t>
            <t>Right now the delay is 20.</t>
            <wrap delay="10">
            <t>But the delay was updated for this option!</t>
            <t>Lines in this reply will be quicker, but not in other options!</t>
            </wrap>
        </option>
        <option t="I am the fourth option" opcol="!green">
            <t>I am the reply to the fourth option.</t>
            <t>I still use delay = 20!</t>
            <t>Even though opcol defined this option's colour as red, it was overwritten with green!</t>
            <option t="I am the first option of the nested split!">
                <t>Obviously we can nest splits!</t>
            </option>
            <option t="I am the second option of the nested split!" namecol="black">
                <t>If you're afraid of making things too complicated, keep in mind two things:</t>
                <t>
                1. Always use proper indentation;
                2. Use extra whitelines to make sections!
                Empty whitelines are ignored!
                </t>
            </option>
            <t>I happen only if the fourth option was selected, but the second choice doesn't matter!</t>
        </option>
        <t>I always happen after any of the four options was finished.</t>
	</dialogue>

## Known Issues
If you want to use a selector (i.e. the player saying "I am @p") in an option, the selector will not have the right clickEvent, instead starting a whisper to the mentioned player. This is hardcoded into Minecraft, but Mojang has acknowledged [the issue](https://bugs.mojang.com/browse/MC-55493). If this gets fixed project DIALOGUE will be updated accordingly, but until then the feature has been disabled.