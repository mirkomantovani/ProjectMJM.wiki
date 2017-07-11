Welcome to the `Lorenzo il Magnifico` game by _**MJM**_ wiki!
In this wiki you will be able to find some general information and requirements for our project.

## INDEX
1. [Specifications Covered](https://github.com/mirkomantovani/ProjectMJM/wiki/SpecificationsCovered)
2. [Game Customizability](https://github.com/mirkomantovani/ProjectMJM/wiki/Customizability)
3. [UML](https://github.com/mirkomantovani/ProjectMJM/wiki/UMLComplete)

## How to start our application:
   In order to start our application you should follow these few upcoming steps:
* At first you should find the `it.polimi.ingsw.ps19.launchers` package where the launchers are stored
* You must run the **Server** before: select the `ServerLauncher` class from the previous package and run it.
* Now it's time for the **Client**: select the `ClientLauncher` class and run it
* You should be now asked to insert the mode connection and the User Interface, insert them and you'll be ready to play!

N.B. You can modify the max number of players by going to it.polimi.ingsw.ps19.constant.NetworkConstants and modifying the MAXPLAYERS constant up to 5 (to activate the fifth player). The server will enqueue the waiting players and it will wait a certaint time (taken from file) until all the players are connected or the timeout expires as requested by the specifications.

## Our Fifth-Player Solution:
We decided to add a little "spicy flavour" to the game by adding the figure of Satan into the game: his goal is to punish other players by subtracting them victory points. He has 99 victory points, and once per round he decides which player to punish preventing them to overcome him.

### Logo
<img src="https://github.com/mirkomantovani/ProjectMJM/blob/master/src/main/resources/MJMLogoTransparent.png" width="48">

That Logo represents our first name first capital letter Matteo, Jimmy (yes, that is how it's pronunciated that strange name), Mirko