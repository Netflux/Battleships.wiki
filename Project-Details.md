## Table of Contents
* [Functional Issues](#functional-issues)
* [Working Sections](#working-sections)
* [Tools for converting VB to C-Sharp](#tools-for-converting-vb-to-c-sharp)
* [Coding Standards](#coding-standards)

## Functional Issues 
1. Unable to place battleship, randomly placed, not according to player's wishes.  
2. If the player is defeated by the AI, the game crashes for a while before displaying a defeat message  
3. Unable to change the alignment of the ship (able to do it a few times for horizontal, vertical is unplayable)  
4. Ships dissappears when trying to force the ships into vertical alignment  
5. Only able to enter up to 2 characters on the high score while displaying 3 in the high score list.  
6. When placing battleship (5x1), error message of unable to place it on board due to unable to fit, game is also unable to start thereafter  
7. No back button to navigate to the main menu.  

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