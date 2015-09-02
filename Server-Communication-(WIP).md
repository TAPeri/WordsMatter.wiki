The Server game object is a singleton and persistent object that provides access to all online services. On the original implementation this object is creating on the Login Scene, after the player introduces her credentials. This game object has three main scripts

* IServerServices
By default, an ILearnRWServer component is added to this object to handle the communication with the iLearnRW server, but other servers or offline versions could be injected by creating a class that implements the interface `IServerServices`

** `ILearnRWServer` 
Contains the implementation for the requests accepted by the iLearnRW server. Use the iLearnRW.server_url to change the URl where the server is running (by default "https://ssl.ilearnrw.eu/ilearnrw"). Enable iLearnRW.debugging to display server raw messages on the GUI.



* `WorldViewServerCommunication`
This script implements the calls to an IServerServices needed during the world view scenes. On Update, this script requests the user dyslexia profile and the game savefiles.

This script is a component of the Server persistent object.

* `ActivityServerCommunication`
This script implements the calls to an IServerServices needed during any of the minigames; most importantly get the content (words or sentences) for the activity. This script is a component of the Server persistent object.

* `GameServerCommunication`
The Loading() methods returns a routine that specifies whether the communication with the server is in progress (WAIT), awaiting for response (READY), an error has occurred (ERROR) or done (IDLE)