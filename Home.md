# Battleships
## Table of Contents
* [Team Members](#team-members)
* [Gameplay Overview](#gameplay-overview)
* [Game Flow](#game-flow)
* [User Interface](#user-interface)
* [Gameplay](#gameplay)
* [Assets](#assets)

## Team Members
1. Kevin Thomas Chew
2. Leslie Ling Yie Jiet
3. Victor Lim Yong Cheng
4. Timothy Chong Kah Sheng

## Gameplay Overview
Battleships is a turn-based game which accomodates two players. The two players go head-to-head in an attempt to destroy their opponents fleet of ships.

The main target platform will be Microsoft Windows, with considerations for Linux operating systems if time permits.

The visual and audio style incorporates semi-realistic elements while adopting a touch of cartoon themes to provide a casual yet satisfying experience.

## Game Flow
### Game Flow Chart
[[images/GameFlow.png]]

The following are sample screenshots that reflect the flow chart as shown above. These are provided as guidelines for the overall design.

### Main Menu Screen - Type 1
[[images/GameFlowScreen1.jpg]]
### Main Menu Screen - Type 2
[[images/GameFlowScreen2.jpg]]
### Gameplay Screen
[[images/GameFlowScreen3.jpg]]
### Highscore Screen
[[images/GameFlowScreen4.jpg]]
### Game Result Screen
[[images/GameFlowScreen5.jpg]]

## User Interface
Below are the explanation of few basic things we will include in our user interface design.

### Main Menu Interface
![](https://cloud.githubusercontent.com/assets/22070823/18634787/1c2b100a-7eb5-11e6-855c-07572d8c3986.jpg)

**A**- Play button ||
_The play button will direct user to start the game._

**B** - Option button (Settings) ||
_The option button will direct user to have changes on bgm music, effect sounds and etc._

**[Not shown on the screenshot]**
-Help button, Exit button

![](https://cloud.githubusercontent.com/assets/22070823/18634808/301dd5fc-7eb5-11e6-919f-9fd87ad14040.jpg)
**C**- Player's Name

**D**- Numbers of Shots ||
_This part will shows the numbers of shots a particular player has used or not used._

**E**- Timer ||
_This part will show the time that each particular player has_

**F**- Game board ||
_This part is where both of the player place their shots_

**G**- Control Hotkeys ||
_This part to show players the Hotkeys they are using. eg. Attack Key, Move Key or etc_

![](https://cloud.githubusercontent.com/assets/22070823/18634809/30534818-7eb5-11e6-9426-2f5b31a10da7.jpg)
H- Summary of the game ||
_This part will show the player's game summary which includes, number of shots used, missed target, boat destroyed and etc_

I- Mini directory

![](https://cloud.githubusercontent.com/assets/22070823/18634810/30bd7698-7eb5-11e6-8ca7-ca3917988422.jpg)
This screenshot shows the high scores of the players recorded from the previous games. 

## Gameplay

**Object Of The Game:**

Be the first to sink all 5 of your opponent's ships

**Contents**

Each player is given 5 different ships. Each ship has a name and the amount of space it takes on the board.
The carrier requires 5 spaces,the battleship requires 4 spaces, the cruiser also require 4 spaces, the submarine requires 3 spaces and last but not least the destroyer requires 2 spaces.

The board has 10 rows and columns for each player. The rows are given alphabetic values to identify its position while the columns are given numeric values. During the game, you are able to see both yours and your opponent's board however you are only able to see your own ships on your side of the board.

To identify a specific position, you call out the row's alphabet and the column's numeric value.
![](http://i.stack.imgur.com/nkNda.png)

e.g. In the image above the red cell's position is B2.

**Rules**

At the beginning of the game, each player gets to choose where to place all 5 of their ships on their side of the board.
A coin is tossed to determine which player starts the game first after both players has finished placing all their ships on the board. On your turn, call out a position on the board where you think your opponent's ship may be. The position called out by you will turn either green or red on the opponents board. It would turn green if is a miss whereas it would turn red if it is a hit. The game will repeat its process until a player manages to sink all 5 of the opponent's ships.

## Assets
**Ships sprite**  
1 Carrier (5x1)  
1 Battleship (4x1)  
2 Cruisers (3x1)  
3 Destroyers (2x1)   
4 Submarines (1x1)  
[Sprites](http://imgur.com/a/77G9R) via [wyrdysm](http://www.wyrdysm.com/phpBB3/viewtopic.php?f=11&t=201&start=75)

**Game Board**  
10 x 10 Grid Board  
via [PE](http://www.pinoyexchange.com/wp-content/uploads/2012/04/BattleshipGameboard.jpg)

**Sounds**  
Background music during the game run-time  
SFX for when a ship is destroyed/sunk  
SFX for ship attack/ shots fired by the battleships  
via [soundbible](http://soundbible.com/tags-battleship.html)


