| Tag |
| --- |
| `command` |

## Description
Using the command element, you can define a (series of) commands to be run. This way, you can let the speaker e.g. give the player items, teleport around or summon mobs. The entire array of minecraft commands is at your disposal (excluding OP commands, which require rights a command block can not have). The forward dash (_/_) is not required.

Similar to [Text](Text) elements, the command element may contain multiple commands on separate lines. The delay is applied between each command run this way. If you want all the commands to run at the same time, use `delay="0"` or an [instant](Instant) element.

Note that all commands run this way are executed by the Tracker, the ender crystal keeping track of everything in project DIALOGUE. This means that, for example, using the selector _@p_ will look for the player nearest to the crystal. Specify coordinates or use [/execute](https://minecraft.gamepedia.com/Commands#execute) to circumvent this if necessary.

## Accepted attributes
* [`delay`](Delay)

## Accepted children
* None

## Example
    <dialogue name="Old Man">
        <t>It's dangerous to go alone, take this.</t>
        <command delay="0">
            /give @p minecraft:diamond_sword
            /give @p minecraft:shield
            /effect @p minecraft:instant_health 1 2 false
        </command>
    </dialogue>
