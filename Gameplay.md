**# Rules**
* **A-J, 1-10 - 10x10 Board**
* **Players must not be able to view each other’s board during the planning phase**
* **Each player will have the following ships to place:**
    -	Carrier (5 long)
    -	Battleship (4 long)
    -	Cruiser (3 long)
    -	Submarine (3 long)
    -	Destroyer (2 long)
* **Players must place ships completely on the board and must not overlap with another ship. The ships must be vertical and horizontal, never diagonal.**
  - The ships will begin next to each-other in pre-set positions in the middle. The player can drag and drop as well as rotate the ships 90 degrees using A and D. The ships will snap to the nearest legal space they can fit within a 1 grid-space area around it. If the ship is too far out or overlaps too much with another ship it will go back to where it was dragged from.

* **Players may not move ships after confirming their positions.**
  - Pressing confirm will end the player’s planning phase.

* **The screen will black out once the first player is done, the second player may start placing once the first player is not looking.**
  - The first player cannot change their positions and the game will then let the second player plan their setup after pressing enter. Once the second player confirms the game will begin.

* **Each players turn will display their own grid where they can target different co-ordinates to attack their opponent’s ships. The ships are not visible.**
  - The first player to place their ships will go first, the grid they looking at is their opponents with the ships invisible. When hovering over a grid space, the square should be highlighted.

* **Players take turns calling co-ordinates (A-5, F-3 etc) if the co-ordinate is the same as one taken by one of the opponent’s ships it is considered a hit. If there is no ship at that position it is a miss. The players cannot choose to fire at a spot that has already been fired at before.**
  - Hitting a target will indicate with an explosion sprite filling the grid space accompanied with a man calling “Hit!”, missing will indicate with a big splash sprite and a man calling “Miss!”. Attempting to fire at a spot that has been targeted already will not change the map or count towards the turn, a man will call “Negative!” when this occurs.

* **If all the co-ordinates of a ship are hit, the ship is considered sunk. The game will announce which ship has been sunk and the destroyed ship will be displayed.**
   - For a short while, the game will display the name of the ship sunk “Enemy Battleship Sunk” for example. The wrecked hull of the ship will be displayed where it was placed instead of the explosions. The sinking will be accompanied by a short sound clip of “My heart will go on”.

* **The first play to sink all of their opponent’s ships is the winner.**
   - A banner stating “Player 1 has won!” for example will cover the middle of the screen. Pressing Enter will start a new game.

### [[Extension Ideas]]