## Table of Contents
* [Functional Issues](#functional-issues)
* [Working Sections](#working-sections)
* [Tools for converting VB to C-Sharp](#tools-for-converting-vb-to-c-sharp)
* [List of all Files](#list-of-all-files)
* [List of Unused Files](#list-of-unused-files)
* [Coding Standards](#coding-standards)
* [TODO, BUG, FIXME comments] (#todo-bug-fixme-comments)
* [Amount of documented code] (#amount-of-documented-code)
* [Potential Features](#potential-features)

## Functional Issues 
1. ~~Unable to place battleship, randomly placed, not according to player's wishes.~~
2. ~~If the player is defeated by the AI, the game crashes for a while before displaying a defeat message.~~
3. ~~Unable to change the alignment of the ship (able to do it a few times for horizontal, vertical is unplayable).~~
4. ~~Ships dissappears when trying to force the ships into vertical alignment.~~
5. ~~Only able to enter up to 2 characters on the high score while displaying 3 in the high score list.~~
6. ~~When placing battleship (5x1), error message of unable to place it on board due to unable to fit, game is also unable to start thereafter.~~
7. ~~No back button to navigate to the main menu.~~
8. ~~Player and AI may destroy an entire ship in one turn if it hits something which are not according to the game rules.~~
9. ~~Players are not able to key in their scores if they lose their game.~~
10. ~~Changes that have been made to the ships' placement during pre-game does not show in-game.~~
11. ~~Game crashes when trying to view the highscores.~~
12. ~~Game crashes when the AI completely destroys any of the player's ships.~~

## Working Sections
1. AI working successfully  
2. Game board and gameplay are working and accurate.  
3. AI Difficulty are unconfirmed

## Tools for converting VB to C-Sharp
The best option would be to use the cloud-based converter from Telerik due to company credibility and the free cost of the application.

**Cloud-based Converter:**

1. http://converter.telerik.com/

2. http://www.carlosag.net/tools/codetranslator/

3. http://codeconverter.sharpdevelop.net/SnippetConverter.aspx

**Offline Converter**

1. http://vbconversions.com/

## Coding Standards
The coding standards are based on the [Microsoft C# Coding Convention](https://msdn.microsoft.com/en-us/library/ff926074.aspx). Besides that, the default coding format provided by Xamarin is used to ensure consistency and ease-of-implementation.

##List of all Files
1) DeploymentController.vb
- Controls player actions during the deployment phase of the game.

2) DiscoveryController.vb
- Handles the battle phase of the game.

3) EndingGameController.vb
- Responsible for managing interactions at the end of the game.

4) GameController.vb
- Manages user input, controlling the game, and displaying the current state of the game.

5) GameLogic.vb
- Opens a new graphics window, load resources, loop the game, and finally end the game.

6) GameResources.vb
- Stores fonts, images, background, ships, and sound, the resources required for the game.

7) GameState.vb
- Represents the state of the gameplay. This is used to control the actions and view displayed to the player.

8) HighScoreController.vb
- Controls the displaying and collecting of high score datas.

9) MenuController.vb
- Handles the drawing and user interactions from the menus in the game, including main menu, game menu and the settings menu.

10) UtilityFunctions.vb
- Stores utility methods for drawing and interactions with the mouse.

11) AIHardPlayer.vb
- This is an AI player. This AI will know the directions of ships when it has found 2 ship tiles and will try to destroy the ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

12) AIMediumPlayer.vb
- This is an AI player. This AI will try and destroy a ship if it has found a ship. It is also a simpler version of the AIHardPlayer.

13) AIOption.vb
- Shows different AI levels

14) AIPlayer.vb
- The AIPlayer is an AI player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

15) AttackResult.vb
- Shows the result after a shot has been made.

16) BattleShipsGame.vb
- It adds both players to the game and make sure that both player's ships are deployed before starting the game. It also allows players to shoot and swap turns between players. It will also check if players are destroyed

17) Direction.vb
- Direction of the ship can be oriented in this file

18) ISeaGrid.vb
- This file contains the interface of a grid. This allows each player to see and attack their opponent's grid.

19) Player.vb
- Player has its own grid and grid of their enemy. It can also check if all ships are deployed and if all ships are destroyed. A player can also attach.

20) ResultOfAttack.vb
- Shows result of an attack

21) SeaGrid.vb
- It is the grid shown at the deployment phase of the game.

22) SeaGridAdapter.vb
- Allows for the change in a sea grid view. Whenever a ship is presented, it changes the view into a sea tile instead of a ship tile.

23) Ship.vb
- Stores details of each ship including name, size, number of hits taken and its location.

24) ShipName.vb
- Stores names of all the ships in the game.

25) Tile.vb
- Tile knows its locations on the grid, if it is a ship and if it has been shot before.

26) TileView.vb
- Displays the values that are visible for a give tile.  

## List of Unused Files
1)ShipName.vb
- It isn't required because Ship.vb already stores the name of each ships.

2)ResultOfAttack.vb
- It isn't required because there is a similar file called AttackResult.vb
  

## TODO BUG FIXME comments  
Below are the codes that marked as comment and it is doubt that it should be FIXED.
![DeplomentController](https://cloud.githubusercontent.com/assets/22070823/18917323/242279b2-85ca-11e6-8f56-a0589192e987.png) 
![GameController](https://cloud.githubusercontent.com/assets/22070823/18917327/2590efb8-85ca-11e6-9bac-6da7732546a7.png)
![MenuController](https://cloud.githubusercontent.com/assets/22070823/18917329/26d3816a-85ca-11e6-9fe3-f2d57688d497.png)
![UltilityFunctions](https://cloud.githubusercontent.com/assets/22070823/18917336/29929eae-85ca-11e6-9b17-fc3bd3024335.png)


## Amount of documented code
All the files below has been documented well.
* DeploymentController.vb
* DiscoveryController.vb
* EndingGameController.vb
* GameController.vb
* GameLogic.vb
* GameState.vb
* HighScoreController.vb
* MenuController.vb
* UltilityFunctions.vb
* AIHardPlayer.vb
* AIMediumPlayer.vb
* AIOption.vb
* AIPlayer.vb
* AttackResult.vb
* BattleShipsGame.vb
* Direction.vb
* ISeaGrid.vb
* Player.vb
* ResultOfAttack.vb
* SeaGrid.vb
* SeaGridAdapter.vb
* Ship.vb
* ShipName.vb
* Title.vb
* TitleView.vb

Additional Comments needed in these following files:
* GameResources.vb
* UltilityFunction.vb

Please refer to section above [TODO, BUG, FIXME comments] (#todo-bug-fixme-comments). Amendment need to be done for those code marked as comment 

## Potential Features  
1. Increase the board size from 10x10 to maybe 12x12 or 15x15.
2. Tells the player what enemy ship did it hit instead of telling the player it 'hits something' when the player lands a hit.  
3. Display the player score at the end of the game.
4. Add sound effects as feedback for the player