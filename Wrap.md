The wrapper tag allows you to define a certain style/colour for a certain area. The tag does not change anything to the structure of your dialogue but only gives you customizability options without having to call on a specific tag to do so. It takes any(?) parameter and applies it in the current context.

#### Example 
            <t>I still use delay = 20!</t>
            <wrap opStyle="ln,om"> <!-- Option Colours default to the textColour, using col will also use default -->
            <option t="I am the first option!">
                <t style="l">I am text!</t>
            </option>
            <option t="I am the second option!">
                <t>This text is only in the first wrap tag</t>
                <wrap col="dark_green" style="oln">
                <t>But this text is in both!</t>
                </wrap>
                <t>I am not in the second wrap tag!</t>
            </option>
            </wrap>

#### Parameters
* [[delay|Delay]] ???
* [[opStyle|Option Style]]
* [[style|Style]]
* [[col|col]]
*
