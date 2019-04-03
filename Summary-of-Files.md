## Player:
-	Contains Game the player is part of 
-	creates grids, adds ships to grid
-	checks if all player ships have been deployed
-	checks if all ships are destroyed
-	returns ships based on name, returns shots taken
-	returns shots missed
-	returns a score, enumerates over ships
-	shoots at point (row and column)
-	randomly deploys ships.

## AIPlayer (Inherits Player):
-	Stores location of last hit by ai player
-	saves the last hit
-	checks if two locations are equal and not equal
-	chooses a valid location to shoot at
-	stores the result of previous shot
-	ai takes a shot
-	fakes thinking time


## AIMediumPlayer(Inherits AIPlayer)
-	shoots around hit tile
-	Has enum for when it’s searching and targeting
-	searches co-ords and targets co-ords based on it’s state (enum)
-	randomly fires until it hits a ship
-	adds targets to stack

## AIHardPlayer (Inherits AIPlayer)
-	AI will tactically shoot around a hit tile and know if there are multiple ships
-	Remembers where it shot
-	remembers why it shot
-	Has enum for when it’s searching, targeting and hitting ships
-	searches co-ords, targets co-ords and and hits co-ords based on it’s state (enum)
-	AI makes decisions on where it hit based on previous hit
-	knows what co-ordinates are from a dead ship
-	creates targets around previous hit
-	rearranges stack of targets based on priority
-	adds targets to stack

## AIOption = Enumeration of Easy, Medium and Hard
## Attack Result:
-	returns result of attack
-	returns the ship hit
-	return description of shot
-	returns row and column of shot
-	sets value to possible attack, (hit, miss, destroyed, shot already)
-	sets value to shot at ship (hit, miss, destroyed, shot already
-	returns text based on the attack on a ship

## Result of attack = Enum (Hit, Miss, destroyed, shot already, game over)

## Ship
-	Stores information on Name, Size, Hits taken, highest row, column, direction
-	returns information on ship name, size, hits taken, row, column and direction
-	creates a new item of class ship named shipname, a list of tiles based on the row, column , direction and the size of the ship.
-	method to remove tiles
-	returns the true or false if the ship is deployed
-	returns true or false if ship is destroyed

## ShipName = Enum of Ship types (None, Tug, Submarine, Destroyer, Battleship, Aircraft Carrier)

## Direction = Enumeration of directions, left/right and up/down

## BattleShipGame:
-	sends notifications once a player’s turn is over
-	returns current player
-	stores the deployed player and adds the ai player after it confirms all ships are deployed
-	assigns each player the other’s grid
-	swaps players turn
-	lets player shoot with the parameters of row and column
-	returns the result of an attack
-	exits game when a players final ship is destroyed

## ISeaGrid
-	stores width and height as integers
-	provides access to a row/column
-	Marks tiles as already shot

## SeaGrid
-	Integer width of 10
-	integer height of 10
-	game tiles width by height
-	dictionary of ships by ship name
-	integer of ships killed
-	indicates when the grid has been changed
-	returns the width of the grid
-	returns the height of the grid
-	returns the ships killed
-	shows a tile based on x and y co-ords
-	checks if all ships are deployed
-	constructor filled with empty tiles
-	allows for ships to be placed on the grid
-	adds ships to the grid
-	returns a message based on attack result when a tile is hit

## SeaGridAdapter
-	switches between sea tiles and ship tiles
-	creates adapter
-	raises changed event
-	change ship tile to water tile
-	indicates that the grid has changed
-	returns the width and height of the grid
-	calls the opponents grid to hit the tile at the row,col co-ords.

## Tile
-	store row and column co-ords of their location
-	stores if it has a ship on the tile
-	stores whether it has been shot or not
-	can set and return shot status
-	 can return row
-	can return column
-	returns ship on tile
-	adds ship to tile
-	removes ship from tile
-	returns miss, sea, hit, ship based on shot
-	allows tiles to be shot, sends message if already shot

## TileView = Enum of tiles (Sea, Miss, Ship, Hit)


## Discovery Controller:
-	Battle Phase
-	Opens main menu
-	attacks using mouse clicks
-	draws game in attack phase

## EndingGameControler:
-	Draws the end screen with win or lose messages
-	handles input at the end of the game that will show scores and end the game

## GameController:
-	controls the game
-	manages user input
-	displays the current state
-	returns the current state
-	returns the players (human and AI)
-	quits game if leaving menu
-	shows menu at the start
-	starts new game and creates ai player based on chosen setting
-	listens for changes and redraws when appropriate
-	listens for attacks being made, proceeds to display message and redraw the screen
-	completes deployment of ships and starts battle phase after adding the players
-	players (human and ai) attack row/column and checks the result
-	checks the result of an attack and switches player or ends the game when appropriate
-	reads key and mouse actions to select a state, mainmenu, gamemenu, settings, deploying, discovering, ending, highscores.
-	draws mainmenu, gamemenu, settings, deploying, discovering, ending, highscores.
-	moves game to new state while remembering previous state
-	ends current state and adds new state
-	ends current state and returns to previous state
-	sets the difficulty

## GameState = Enum of states (ViewingMainMenu, ViewingGameMenu, ViewingHighScores, AlteringSettings, Deploying, Discovering, EndingGame, Quitting)





## Deployment controller:
-	controls players actions
-	many constants
-	handles user input, selecting, deploying and changing direction of ships that are being added. random deployment and ending deployment.
-	checks user clicks for deployment and places ships in valid location selected.
-	draws the deployment screen showing field and ships (buttons, ships and sea)
-	selects the current ship that is under the mouse as and goes back to placement

## GameLogic:
-	opens new window 800,600 res
-	loads resources
-	plays music
-	loops input and drawing
-	stops music
-	frees resources

## GameResources:
-	Loads Images
-	Loads Sounds
-	Loads Music
-	Loads Font
-	Makes loading screen for each with loading message (loading xxx….)

## HighScoreController:
-	Displays and stores high score data
-	saves scores to file
-	struct of name and score value
-	makes score comparable to help sorting
-	creates list of scores from reading text file
-	saves scores back to the text file with new score
-	Draws list of high scores on screen
-	handles user input during score screen
-	reads the user’s name for high score





## MenuController:
-	Handles drawing and interactions of the menu
-	2d array of strings serving as menus for main, game and setup
-	lots of constants
-	processes user input in menu
-	handles input in setup menu
-	handles input in game menu
-	handles input of a menu
-	draws main and game menus
-	draws settings menu and main menu together
-	draws menu at specified level
-	determines if the mouse is over a main menu button
-	determines if a mouse is over a menu button
-	calls specified action based on what menu and what button was clicked in the menu

## Utility Functions:
-	determines if mouse is in a rectangle
-	draws a field on the grid showing the players ships
-	draws a small field on the grid showing the attacks made and player’s ships
-	draws players grid and ships
-	displays a message
-	draws the message
-	draws the background for the current state (menu, discover, deploy)
-	adds animations for explosions and splashes and updates them.
-	draws animation sequences frame by frame
