# Server
**Singleton pattern** with private constructor and getInstance() method to prevent any other instantiation of the server.
When created the Server starts the listening on both Socket port and RMI.

* **Observer pattern** to let the listeners notify the Server that a new client has connected passing the abstract Runnable object ClientHandler (implemented by concrete socket and RMI handlers) to the server.
* A ClientHandler is a Thread that is gonna handle a single Client for the entire game, filtering and allowing messages from the client and sending them over the right Network Interface.
* When reaching the [`NetworkConstants.MINPLAYERS`](https://github.com/mirkomantovani/ProjectMJM/blob/master/src/main/java/it/polimi/ingsw/ps19/constant/NetworkConstants.java) a timer starts, and if the timer expires or the number of clients connected reaches [`NetworkConstants.MAXPLAYERS`] (https://github.com/mirkomantovani/ProjectMJM/blob/master/src/main/java/it/polimi/ingsw/ps19/constant/NetworkConstants.java) the match starts.
* ExecutorService Thread Pool used to Run MatchHandlers and a HashMap to store futures return by the executes, they’ll be needed to be able to stop the execution when the Match is finished.
