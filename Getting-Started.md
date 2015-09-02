This project contains the code and assets for the Words Matter game, whose development started at the University of Malta as part of the iLearnRW project. The game uses the Unity3D engine and all scripts are written in C#. 

## Running the game on Unity3D editor
Once the code has been imported into a Unity3D project, find and open the starting scene at `Assets/Login/Scene`, and press play! By default, the game will try to connect with the iLearnRW server available at https://ssl.ilearnrw.eu/ilearnrw. The code for this server is available at [this other github repository](https://github.com/mpakarlsson/ilearnrw-service). To run the game against a different URL (e.g. to test the game with a local version of the server), change the static variable `server_url` on the file `Assets/ServerInterface/Code/Networking Helpers/ILearnRWServer.cs`.

## Deploying the game
The original game was designed for Android tablets and to be accessible at the PlayStore. To replicate this set up make sure to check the `Split Application Binary` box under `Publishing Settings`.

All the code is platform independent with two exception:

* Android downloader: the downloader method in the class `Assets/Login/Code/LoginHandlerV2.cs`, which is used to fetch the .obb file from the PlayStore. Comment out this code to avoid errors.
* Android Text-to-speech: the class `Assets/TTS/TTS_Android.cs` will only work for Android and the alternative (based on Google Translate) will not always work. The game will run without TTS capabilities if neither solution work. To add alternative solutions, implement the selection at `Assets/ServerInterface/Code/Server Communication Objects/WorldViewServerCommunication.cs` on the `Update()` method.
