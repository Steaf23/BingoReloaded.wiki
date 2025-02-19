All commands (except for bingo reload) only affect the world that the command sender is in. Bingo commands cannot be done through the console.
<br>
Listed below are all available sub-commands under the `/bingo` command.

## Commands
- ### `/bingo` <sup>*since v1.0.0*</sup><br>
	Shows the team selection menu to players and shows the bingo settings menu to players with the `bingo.admin` permission. View the wiki page on [Bingo Menu](https://github.com/Steaf23/BingoReloaded/wiki/Bingo-Menu) to read more about the settings menu.
- ### `/bingo start` <sup>*since v1.0.0*</sup><br>
	Starts the game instantly with currently enabled settings and teams. Can only be used when the game has not yet started.
- ### `/bingo end` <sup>*since v1.0.0*</sup><br>
	Ends the currently ongoing game immediately, without announcing a winner. Should only be used to just cancel a game.
- ### `/bingo getcard` <sup>*since v1.0.0*</sup><br>
	Obtain the bingo card. Use when you lose the bingo card for any reason. Later versions of the plugin make it pretty hard to lose the card but this command still exists just in case.
- ### `/bingo back` <sup>*since v1.0.0*</sup><br>
	Alternate way to teleport back to the place you died. gets executed by the chat message that appears when you die.
- ### `/bingo leave` <sup>*since v1.0.0*</sup><br>
	command used to leave any team joined on a game. This can also be done using the join menu.
- ### `/bingo join`
	Join the game by selecting a team to play in, alternatively, this command can also be used to leave the game or to join a random team.
	A player that has not selected a team will be put in a random team when the game starts.
- ### `/bingo deathmatch` <sup>*since v1.1.0*</sup><br>
	Start a bingo deathmatch between all teams. During deathmatch next player to complete the task provided in the chat will win the game. Read more about deathmatch [here](https://github.com/Steaf23/BingoReloaded/wiki/Gamemodes#deathmatch).