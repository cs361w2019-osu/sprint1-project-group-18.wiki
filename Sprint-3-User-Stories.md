# Captain's Quarters
As a player, I want to be able to sink an enemy ship by hitting a particular square it occupies so that the game has more engaging mechanics.

### How will this be displayed to the player? 
The first time a captain's quarters is hit, the square turns red. Any red square can be attacked as many times as the player wishes. If the player attacks a captain's quarters again, all squares of that ship turn red, and the ship is sunk.

### How will captain's quarters' placement be decided?
Randomly per ship upon placement

## Tests
* Players can attack hit squares multiple times
* Ships are sunk when CQ is destroyed
* Armored CQs that 2 hits


# Sonar Pulse
As a player, I want to be able to use a sonar pulse to find enemy ships in a large area so that I have more option of actions I can take.

### Where can you use the sonar?
The center square must be on the board, but there are no other requirements for placement. It can only be used if at least one enemy ship has been sunk. 

### What if the player tries to use sonar while a ship is not sunk?
The player receives an alert telling them to sink a ship.

### What if a previously hit square is scanned?
Hits and Misses are prioritized, and will stay displaying white or red after a scan.

## Tests
* Sonar button can not clicked while no ships have been sunk
* Sonar can only be used twice
* Hit and Miss colors take priority over sonar pulse colors 
