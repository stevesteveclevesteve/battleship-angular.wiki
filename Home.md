## If you don't care about the code, and just want to play the game, you can play it [here](http://angular-battleship.s3-website.us-east-2.amazonaws.com/) (hosted on AWS):

# Welcome to the battleship-angular wiki!

This project is my way of getting more familiar with the functionality of angular.  

To play the game, serve it via angular cli using ng serve --open.  Once the app starts, it is your turn.  Select a square in the upper grid.  You will see a target and the confirm fire button will "light up."  Click confirm fire, and you will see if your shot was a hit (red) or a miss (white).  After your turn, the cpu opponent will fire a shot.  There's a 2-second delay built in to make it feel a bit more natural.  You will only see the location of the shot if it is a hit.  The back and forth will continue until all ships are sunk by one team.  You can start a new game by refreshing the page.

Still to add:
* manual layout of ships
* some basic improvements of enemy shot selection

Known Issues:
* last significant update appears to have caused an issue where the player's ship grid gets distorted if too many enemy shots have hit.  I plan on fixing this.


