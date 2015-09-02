1. Set up a server connection for the activity (i.e. instantiate ActivityServerCommunication.cs).

2. Set up the parameters for the activity using the method setActivityParameters() and invoke the load() method to fetch the content of the activity. 

3. Once the content has been fetched (Loading().status() == RoutineStatus.READY), use a snippet of code similar to the handleImmediateActivityStart() method in ProgressScript. This method creates the necessary data for the game to be launched correctly and stores it in the persistent object

4. To process the results of the game, use code similar to the attemptActivityDebrief() method on ProgressScript, and initiates the loading of the next scene.