The delay [[parameter|Parameters]] should be a positive(?) integer which represents the number of in game [ticks](http://minecraft.gamepedia.com/Tick) between two different actions of the dialogue. An action can entail such things as printing a line of text, executing a command or prompting an option. 

    <dialogue delay="20">
      <t>I use delay 20</t>
      <wrap delay="24">
      <t>Now the delay is updated</t>
      <commmand>/say The delay is now 24 ticks</command>
      <wrap>
      <t>Now the delay is 20 again</t>
    </dialogue>



