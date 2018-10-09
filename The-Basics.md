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

After the three lines, the player gets two options presented to him, both contained in adjacent [`<option>`](Option) elements. Project DIALOGUE interprets options that follow each other to be presented at the same time; if an element exists between two options they will be interpreted as seperate choice points.

The first option, where the player confronts the talking pig with its talking, contains some more text and a command that kills all pigs (if you are using something like this in your world, I would recommend being a bit more selective and using coordinates and a radius or something.)

The options look like this in-game:

![bacon1](https://raw.githubusercontent.com/wiki/Superkebabbie/projectDIALOGUE/res/bacon1.png)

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

![bacon2](https://raw.githubusercontent.com/wiki/Superkebabbie/projectDIALOGUE/res/bacon2.png)

We've used the [namecol](Name-Colour) attribute to give the name prefix of the texts a nice representative pink colour, and the [opcol](Option-Colour) attribute to make the options different shades of yellow. Now they can be easily distinguished! Note that how the option colour defines a list of consecutive colour for each option, for more on how that works see [its page](Option-Colour).

Attributes give the option to make texts, names and options all colours minecraft supports, make them bold, italic, underlined and/or strikethrough or even obfuscated. The relevant attributes and how to use them can be found on their respective pages as well. It is even possible to change the colour and style within a line using formatting codes or the [`<concat>`](Concatenate) element.

There are many options in project DIALOGUE, and I can't go into them all here without undermining the idea of a 'basic' tutorial. I would recommend going through the wiki and keep an eye on any video tutorials we may make. And, if you can not find what you want, we are always excited to listen to feedback, either on the issue tracker (for when something is broken) or the forum (when you have a good idea).

### Scoping
One important thing to note on attributes is that the apply to everything contained in its element. This means that if you have an option in which you define `col="green"`, every piece of text in that option will be green, but not in any sibling options. Everything below the attribute has that property, but outside that element it does not apply:

```
<dialogue col="gold">
    <t>I am gold!</t>
    <option t="option 1" col="green">
        <t>I am green!</t>
        <option t="nested option 1">
            <t>Still green!<t>
        </option>
        <option t="nested option 2" col="blue">
            <t>I am blue</t>
            <t col="red">I am red!</t>
        </option>
    </option>
    <option t="option 2">
        <t>I am still gold!</t>
    </option>
</dialogue>
```


## [MC 1.12 and older/using Project DIALOGUE 1.2] Using MCEdit to get your dialogue in your world
Provided that you have an XML file with your dialogue, you of course now want it in your world so players may interact with it. In older worlds that do not have datapacks Project DIALOGUE can be inserted as command blocks into a world, and you can use MCEdit to do exactly that.

We are aware there are multiple releases of MCEdit going around nowadays, but project DIALOGUE was developed and tested using [MCEdit Unified](https://www.mcedit-unified.net/). We do not guarantee success with using project DIALOGUE on other releases and will not go into issues resulting from the use of such release.

In MCEdit, select an area with the selection tool and go to the Filter tool. Select Project DIALOGUE in the filter list. You will be presented with three checkboxes:
- **Generate base (do once per world!)**: if this checkbox is marked, the filter will spawn some command blocks and an ender crystal that together keep track of all the variables needed for the project to run. We call this cluster of blocks the *base*. It will also spawn a small tower of blocks that intiate the necessary scoreboard objectives (and do some other one time things). This tower removes itself after running once, so you will not see this in-game. These block disappear, that is normal. As the hint suggests, you need to run this once, and **no more**.
- **Compact mode**: if this box is checked, project DIALOGUE will use the minimal amount of space to place the command blocks. If not marked, all command blocks are placed so that each command block remains accessible, so you can look at their contents without having to break other blocks. If you are troubleshooting or customizing we recommend unchecking this box, otherwise just leave it checked.
- **Old minecraft world (if world is pre 1.11)**: this checkbox enables compatibility with minecraft worlds of 1.10 and earlier. In version 1.11 entity names were redone, and this box ensures the right name is used. If you are using a world from a 1.9 or 1.10 world, check this box, otherwise uncheck it.

If you've properly configured these settings you can now press the filter button, and MCEdit will ask for an XML file. Select your file, and the filter runs!

You might get an assortment of errors because of mistakes in the XML or misused element/attributes. [This page](Errors) should help you figuring out what these errors mean.

Project DIALOGUE will attempt to place all its command blocks within the selected area, but if not enough space is available it will give a warning and proceed along the Z-axis.

If you are happy with how the blocks came out, save the world and go into game!

### Regarding command block placement
In theory, you are free to move the blocks that project DIALOGUE generates around, as long as you dont separate chains: **don't separate command blocks that are grouped together**. However, you must keep in mind that all command blocks must be in loaded chunks to function. For the dialogues themselves this means you could place them in the chunks where the dialogue should be used, or in spawn. For the *base*, which is required for all dialogues, it is probably best if you put in the always loaded spawn chunks. Better yet, we recommend you just put everything in the spawn chunks. One of project DIALOGUE's major design pillars was minimal computational cost as to minimize lag, and as a result most of the blocks are not active until the relevant DIALOGUE becomes active.

![mcedit](https://raw.githubusercontent.com/wiki/Superkebabbie/projectDIALOGUE/res/mcedit.png)


## [MC 1.13 and newer/using Project DIALOGUE 1.3] Using the app to get your dialogue in your world
Version 1.13 (and newer) of Project DIALOGUE use datapacks to run all its computations. All you have to do is provide your created XML file to the app, tell it where to put its output and press "GO!". It will produce a folder named `PD`, which should go in the `datapacks` folder of your world, just like you would install any other datapack. It does not matter whether you set the app to output directly to that folder or whether you move it there later.

![app](https://raw.githubusercontent.com/wiki/Superkebabbie/projectDIALOGUE/res/app.png)
![app](https://user-images.githubusercontent.com/10656497/46696102-a7693380-cc11-11e8-8498-fdde2dcc20c7.JPG)

## Activating the dialogue in-game
In-game you can admire the command blocks produced, but you'll probably notice the severe lack of anything happening, or any buttons or levers to start the dialogues.

The tracker, the ender crystal floating in the base, holds all the variables used to keep track of dialogue progress, including which one is currently active. To activate a dialogue, all you need to do is set that variable to the relevant number.

You probably haven't seen any numbers just yet, but project DIALOGUE numbers each dialogue, the first one getting the number 1 and each consecutive one getting one number higher. You can customize these numbers using the [number](Number) attribute, but it is not recommended you use that unless you know what you're doing.

If you know the number of the dialogue you want to activate, you need only use any method of altering the trackers score for the dummy objective `dNum`. To make this easy, the tracker has a [tag](https://minecraft.gamepedia.com/Scoreboard#Tags) `tracker`, so you can select it using `@e[tag=tracker]`. Thus, the basic method of activating a dialogue is the command:

```
/scoreboard players set @e[tag=tracker] dNum N
```

In this command, replace `N` with the number you wish to activate. After a dialogue has completed dNum is automatically set back to 0. You can use this to check whether a dialogue is still active. Note that if all players leave the game before an active dialogue is completed, the dialogue may never complete. The tracker also emits a smoke effect if a dialogue is currently active.

![smoke](https://raw.githubusercontent.com/wiki/Superkebabbie/projectDIALOGUE/res/smoke.png)