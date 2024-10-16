# Auto Bingo Commands (V 2.1)
Bingo Reloaded v1.5.0 adds a set of commands that can be used from the console or by a `bingo.admin` player in-game. The purpose of these commands, as the name suggests, is to remove the middle man and automate bingo games more for server owners that want this plugin to work on its own. 

All commands are tab completable. See the list of commands below for a full list.
All commands require the <world_name> argument. This argument specifies what world the command should apply to. 
For the default SINGULAR configuration this argument will be suggested when typing, but is the same name as the defaultWorldName option.

Just like the /bingo menu settings, these commands apply to any future games of bingo until the server restarts or the option is overwritten by a new command.

## Commands


- ### `/autobingo <world_name> create`
	Creates a new world to play bingo on. This will create a world in the plugin folder. Worlds for nether and end dimensions are created as well. You cannot create 2 worlds with the same name. <br>***A world must be created first to perform any other commands on it.***

	Arguments: -

- ### `/autobingo <world_name> destroy`
	Destroys a created world. This will remove the world folder associated with this world, so make sure all players have left.
<br>(The other way worlds get deleted is when the plugin reloads/ restarts.)

	Arguments: -

- ### `/autobingo <world_name> addplayer <player_name>`
	Teleports the given player to this world's spawn point.

	Arguments: -

- ### `/autobingo <world_name> kickplayer <player_name> <target_world>`
	Teleports the given player to the target_world's spawn point if they are present in the given world.

	Arguments: -

- ### `/autobingo <world_name> kickplayers <target_world>`
	Teleports all players of world_name to the target_world's spawn point.

	Arguments: -

- ### `/autobingo <world_name> start`
	Starts the bingo game. A single session/bingo world can only have 1 active game at a time. 

	Arguments: -

- ### `/autobingo <world_name> end`
	Ends the bingo game. alias for /bingo end.
    
    Arguments: -

- ### `/autobingo <world_name> gamemode <gamemode>`
  Set the gamemode to use in the bingo game
  
  Arguments:
  - *Required** `<gamemode>`: can be any of: 
    - 'regular' 
    - 'lockout'
    - 'complete'
    - 'countdown'
  - *Required** `<cardsize>`: can be any of:
    - '3'
    - '5'

- ### `/autobingo <world_name> kit <name>`
	Select the kit to use in the bingo game.

	Arguments:
  - *Required** `<name>`: can be any of: 
    - 'hardcore' 
    - 'normal'
    - 'overpowered'
    - 'reloaded'
    - 'custom_1' through 'custom_5' (if undefined defaults to hardcore)

- ### `/autobingo <world_name> effects <effect_name | all | none> [true | false]`
	Select the effects to use in the bingo game.

	Arguments:
  - *Required** `<effect_name | all | none>`: can be any of: 
    - 'all' (select all effects)
    - 'none' (select no effects)
    - 'water_breathing'
    - 'night_vision'
    - 'fire_resistance'
    - 'no_fall' (no fall damage)
    - 'card_speed' (speed I when holding card)
  - *Optional** `[true | false]`: (doesn't apply to 'all' and 'none') can be any of:
    - 'false' turn off this effect in the bingo game.
    - 'true' turn on this effect in the bingo game.

- ### `/autobingo <world_name> card <card_name> [card_seed]`
	Select the card to use in the bingo game.

	Arguments:
  - *Required** `<card_name>`: exact name of the card (i.e. 'default_card')
  - *Optional** `[card_seed]`: select a card seed, with the same seed, and card_name, the same exact card tasks will also be generated.
    - Default value is 0, meaning no seed is used.

- ### `/autobingo <world_name> teamsize <teamsize>`
	Select the maximum amount of players per team in the bingo game.

	**Note**: This will remove all players from existing teams when the new value is smaller than the old value.

    Arguments:
  - *Required** `<teamsize>`: 

- ### `/autobingo <world_name> countdown <true | false>`
  Enable countdown mode, set the duration of this gamemode using /autobingo duration.

  Arguments:
  - *Required** `<true | false>`: enable countdown mode when true.

- ### `/autobingo <world_name> duration <minutes>`
	Select the duration of the timer in countdown mode. This command has no effect when countdown is set to false.

	Arguments:
  - *Required** `<minutes>`: duration in minutes from 1 to 60.

- ### `/autobingo <world_name> team <player_name> <team_name | none | auto>`
  Add the given player to the given team, using none will remove the player from any team they are on.

  Arguments:
  - *Required** `<player_name>`: name of the player to select a team for.
  - *Required** `<team_name | none | auto>`: the name / id of the team, found in `/bingo teams` for custom made teams
    - Use 'none' to remove the player from all teams
    - Use 'auto' to allow the plugin to pick the best team for the player when the game starts.

- ### `/autobingo <world_name> preset <load | save | remove> <preset_name>`
  Select a settings preset to use for the next game.
  - *Required** `<load | save | remove>`: 
    - Specify whether to load, save, or remove a preset.
    - **Note**: when loading a preset, all previously selected settings for this game will be overwritten by the selected preset.
  - *Required** `<preset name>`: The name of the preset.
  
- ### `/autobingo <world_name> vote <player_name> <vote_category> <vote_for>`
	Place a vote for a specific category in the autobingo game, posing as a player.
  This is mainly used if you need a custom voting system, which may involve ranks and different permissions etc.. 

	Arguments:
  - *Required** `<player_name>`: The name of the player to cast a vote from.
  - *Required** `<vote_category>`: can be any of:
      - 'kits'
      - 'gamemodes'
      - 'cards'
  - *Required** `<vote_for>`: The specific item within the vote category to vote for.

## Example
Example of how you can set up a game using only autobingo commands:

```
/autobingo card my_epic_card

/autobingo effects all
/autobingo effects no_fall false
/autobingo effects card_speed false
* the above 3 commands will turn on all effects except no_fall and card_speed *

/autobingo kit overpowered

/autobingo countdown true
/autobingo duration 20

/autobingo gamemode lockout 5
/autobingo start

```
