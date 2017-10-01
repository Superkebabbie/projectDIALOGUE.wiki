This page is all about your first time using Project DIALOGUE, from making an XML file to activating your dialogue in Minecraft itself.

## Making an XML file
Project DIALOGUE is all about a set of dialogues written by you, converted to a collection of command blocks in the game that can make your dialogue come to life. To define this dialogue, the project uses a standard 'markup' language: XML.

Explaining exactly how XML works would require a whole page of itself, and has already been done well [many times before](https://www.w3schools.com/xml/). Suffice to say it defines tree-like structures, much like a dialogue looks like (at least in game terms, on which this was based). An NPC will say some things, the player gets an opportunity to reply and based on which reply was selected, the NPC will say something else. Within that selected reply might be another interaction, etc. etc. The dialogue *branches*, like a tree.

A tree consists out of *elements*, such as `<dialogue>` and `<t>`. An element may have *attributes*, defining details/properties of that element. Finally, an element contains things (between its opening and closing tag), such as other elements or text.

To start an XML file for project DIALOGUE, make an empty XML file. We open with the [`<collection>`](Collection) element. The collection tag simply contains everything; it signals the start (and end) of the file. It's a good habit to write the closing tag immediately, so our file will look like this:

```
<collection>

</collection>
```

As defined on [its page](Collection), the collection element only contains dialogue element. These are the elements that actually translate to a series of actions in-game, so let's add one:

```
<collection>
    <dialogue name="Bacon the Talking Pig">
        
    </dialogue>
</collection>
```

This file now defines one dialogue. We used the [name](Name) attribute to call this speaker "Bacon the Talking Pig", this name will be shown in front of everything said in this dialogue. However, this dialogue currently contains nothing, so let's add some text. This is done using the [`<t>`](Text) element, which contains some text to be said.

```
<collection>
    <dialogue name="Bacon the Talking Pig">
        <t>Oink!</t>
    </dialogue>
</collection>
```

In theory, this is the most basic form a dialogue can take. The name is even an added detail, the name does not have to be defined (in which case nothing will be shown before the dialogue's text). But, of course, you can do so much more! The collection can contain many many more dialogue elements, and the dialogue can contain much more text, commands, formatting and of course, choice points!

Let's make our dialogue slightly more complicated:

```
<collection>
    <dialogue name="Bacon the Talking Pig" delay="60">
        <t>I really wish I had some carrots right now...</t>
        <t>Oh shit a human!</t>
        <t>Ehh... Oink?</t>
        <option t="I heard that!">
            <t>I've been made!</t>
            <t>Initiate self-destruct protocol!</t>
            <command>/kill @e[type=pig]</command>
        </option>
        <option t="What?!">
            <t>Oink.</t>
        </option>
    </dialogue>
</collection>
```

There are now three lines of text, and the game will print them to the chat at predetermined intervals. By default this is 40 ticks, or 2 seconds, but we have used the [delay](Delay) attribute in the dialogue to determine the time between lines of text should be 60 ticks.

After the three lines, the player gets two options presented to him, both contained in adjacent [`<option>`](Option) elements. Project DIALOGUE interprets options that follow each other to be presented at the same time; if something exists between two options they will be interpreted as seperate choice points.

The first option, where the player confronts the talking pig with its talking, contains some more text and a command that kills all pigs (if you are using something like this in your world, I would recommend being a bit more selective and using coordinates and a radius or something.)

The options look like this in-game:

![text](https://raw.githubusercontent.com/wiki/Superkebabbie/projectDIALOGUE/res/bacon1.png)

It's a start, but as you can see the clickable options are hard to distinguish from the text. To coutner this, we should add some formatting:

```
<collection>
    <dialogue name="Bacon the Talking Pig" delay="60" namecol="light_purple" opcol="gold,yellow">
        <t>I really wish I had some carrots right now...</t>
        <t>Oh shit a human!</t>
        <t>Ehh... Oink?</t>
        <option t="I heard that!">
            <t>I've been made!</t>
            <t>Initiate self-destruct protocol!</t>
            <command>/kill @e[type=pig]</command>
        </option>
        <option t="What?!">
            <t>Oink.</t>
        </option>
    </dialogue>
</collection>
```

(https://raw.githubusercontent.com/wiki/Superkebabbie/projectDIALOGUE/res/bacon2.png)