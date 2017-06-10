The Option tag allows for click events in your dialogue. Each Option tag in the same layer of indentation will be prompted at the same time (see also the [[formatting guide|Formatting Guide]]). If a (the?) player clicks on an option, the code in that block will be executed. Options also follow [[convergence|Convergence]]. An option tag looks like this:

    <option t="I am the first option"> <!-- t is the text shown in the response -->
      <t>I am the reply to the first option!</t>
    </option>
    <option t="I am the second option">
      <t>I am the reply to the second option!</t>
    </option>

The t used here is not a fully realized \<t\> tag but just the text that will the option.

#### Parameters:
* [[opCo|Option Colour]]
* 

