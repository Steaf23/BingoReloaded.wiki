Bingo Reloaded provides a few ways to format text when for example changing the scoreboard text or when making a translation.

Below are all types of formatting available.
This formatting style is supported for translation files, scoreboard lines in scoreboards.yml and placeholder formats in placeholders.yml

More information on translations can be found [here!](https://github.com/Steaf23/BingoReloaded/wiki/Translations)

## Basics
- Messages in this plugin are being formatted by MiniMessage, which is developed by the adventure library, learn more about how to format using minimessage [here](https://docs.advntr.dev/minimessage/format.html).

# Added Formats
Bingo Reloaded adds several components to this formatting to format the plugins messages in unique ways that you should be aware of.

## Arguments
- ***Numbered***: 
  <br>
  Appears in translations and placeholders. Can take the form of <0> or {0} (for legacy reasons).
  <br>
  **Example**: `Team <0> completed <1> at <2>!` -> `Team Orange completed 1x Dirt at 00:12!`
  - Numbered arguments have a set order which when changed can appear differently, which is useful for translations to keep sentences grammatically correct.
  	- If the above example was written as `Team <2> completed <0> at <1>` instead, it would be formatted as `Team 00:12 completed Orange at 1x Dirt`...
  - They are either explained next to the line in which they are required or can easily be inferred based on the context of the message.
  - You can add as many arguments as you wanted, or leave out certain arguments, while adding new numbers that aren't specified will remove them from the text.
  	- Rewriting the above example like `Team <0> <0> completed a task (<3>) at <2>` would be formatted as `Team Orange Orange completed a task () at 00:12`.
- ***Named***: 
  <br>
  Appears in scoreboards.yml. Takes the form of {name}.
  <br>
  **Example**: `Kit: {kit}` -> `Kit: Overpowered`
  - The meaning of each argument will be described near where it's used. (in the case for scoreboards, all usable arguments are explained in the scoreboards.yml file at the top of each board.
  - Arguments can be used however many times you want to put it inside the text and not all arguments have to be used in the text.

## Placeholders

- Placeholders from PlaceholderAPI can just be written out normally e.g. `%bingoreloaded_team_name%` will be changed into `Orange` (if you joined the orange team) by PlaceholderAPI.

- Placholders can contain anything except arguments which means it's possible to declare other formatting found in this document to the given text.

## Miscellaneous
- <tiny:'text'> ***Tiny capital letters***:
  <br>
  **Example:** `<tiny:'I am written in small caps'>, and I am written in normal letters`
  <br>
  - Minecraft's default font provides small capital letters, if you have never seen them, give it a try!
- <bingo_translate:'key'> ***Translation paths***:
  <br>
  **Example:** `<bingo_translate:'game.item.completed':'Pink,1x Emerald,12:23'>` -> `Team Pink completed 1x Emerald at 12:23`
  <br>
  - the given text inside the argument needs to match an existing translation key in the configured translation. If this translation requires arguments, they can be added as a comma separated list after the key as shown in the example.
  - Used primarily outside of the translation file, like in scoreboards.yml to set the title of the scoreboard.
  - Can be used inside of the translation file as well, but be careful to not create cyclic references like defining `game.timer.duration: "<bing-translation:'game.timer.time_left'>"` followed by `game.timer.time_left: "<bingo_translation:'game.timer.duration'>"` will not work and the plugin will send a warning if it could be detected.

## Tip
If you don't know how to use certain elements or want more examples, take a look at the translation files or the other configuration files. 
<br>
Feel free to experiment!