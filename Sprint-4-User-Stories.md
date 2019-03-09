# Submarine
As a player, I want a ship type that can be placed underwater or on the surface to add extra depth (😘) to the gameplay. 

### How do you tell the sub to be on the surface or underwater?
We could create an underwater boolean in the Ship class to let the game know if sub is submerged or not.
### What square is used to place a sub?
Opposite end of submarine's captains quarters.
### How does rotating a sub work?
Rotate same as other ships.
### The captain's quarters are static. Is it displayed in some way?
Should be displayed the same as sprint 3.
### Confirmation
The submarine implementation is considered complete when it can be placed successfully, attacked by a laser if underwater, and attacked by a conventional bomb if not underwater. 

# Space Laser
As a player, I want a weapon type that can hit underwater targets so I can counter submarines

### How is hitting two ships displayed?
Hitting multiple ships acts as normal. It does not specify if multiple ships were hit.
### Confirmation 
The laser implementation is done when the laser is enabled after two ships are sunk, as well as its ability to attack both a surface ship and a submarine while correctly displaying the result. 

# Moving the fleet

As a player, I want to be able to move my ships so I can be more strategic with my gameplay.

### How does moving the fleet change how hits/misses are displayed?
The hits on a ship will move correspondingly to a shift in the fleet, keeping the red square on the ship. A miss will stay in the same block unless a ship is moved on top of that.  
### Do sunk ships move, and if they don't, do they prevent other ships from moving?
Yes sunk ships will move, and they do not prevent other ships from moving.
### How does moving submarines and surface ships interact?
The subs will move accordingly with the fleet. If there is a ship that cannot be moved (i.e at the edge) and a sub would overlap with it, the sub will not go under the ship. 
### Confirmation
The fleet moving feature is considered complete when the fleet can be shifted without any errors, while handling edge cases such as a ship that is sunk or at the end of the board are handled appropriately.