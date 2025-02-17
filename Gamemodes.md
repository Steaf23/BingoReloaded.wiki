There are **4** gamemodes available to play. Each gamemode has separate settings that can be configured when selecting the gamemode in the `/bingo` menu.
Below are all gamemodes alongside the mode specific settings they contain. Refer to [Bingo Menu](https://github.com/Steaf23/BingoReloaded/wiki/Bingo-Menu) for more information.

Gamemodes can be voted for using `/bingo vote` or by right-clicking the vote item by any player with the `bingo.player` permission (which is everyone by default)

### Card Size
Card size is a setting that applies for every gamemode. Can be set to either 3 or 5 and controls how many rows and columns the bingo card will have. If you want shorter games, you can use a card size of 3.

- ## Regular
  Standard way to play bingo. The first team to complete 1 line going horizontally, vertically or diagonally to win the game.

  ### Mode specific settings
	- ***Different cards generated per team***: Determines whether to generate separate cards per team or if every team should get the same tasks on their card.

- ## Complete-X
  Compete to complete as many tasks as possible. First team to complete the amount of tasks required by the complete goal wins the game.

  When the setting `countdown` is set to duration or time limit, the game will choose a winner based on how many tasks each team completed at the end, instead of using the complete goal.
  
  ### Mode specific settings
	- ***Different cards generated per team***: Determines whether to generate separate cards per team or if every team should get the same tasks on their card.
	- ***Complete goal***: Determines the amount of tasks that need to be completed by a team to win. By default will be set to all of the tasks.
  
- ## Lockout
  Be the first to complete the majority of the card to win. But there is a catch, items that other teams have gathered cannot be used again!
  Additionally, if a team cannot catch up to the leading team anymore, they will be elimated from the and are forced to spectate the rest of the game.
  
- ## Hot-Swap
  Similar to Lockout, however, instead of lockout out that task, a new one gets generated in its place. Play to complete the amount of tasks specified by the complete goal. 

  When the setting `countdown` is set to duration or time limit, the game will choose a winner based on how many tasks each team completed at the end, instead of using the complete goal.
  
  ### Mode specific settings
  	- ***Complete goal***: Determines the amount of tasks that need to be completed by a team to win. By default will be set to all of the tasks.
  	- ***Expire tasks***: By default, tasks will not expire. By enabling this setting every task will expire after a random amount of time and gets swapped for a new one.