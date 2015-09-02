As any other Unity3D project, Words Matter is built around scenes. All the scenes in the project contain a `GlobObj` game object that takes care of the initialisation.

## Login Scene
This scene is the first thing that players encounters. It provides a simple GUI in which the student (and optionally the teacher) has to provide the credentials to log in.

The script `LoginWindowInitter.cs` attached to the game object `GlobObj ` initialises the scene while `LoginHandlerV2.cs` controls the GUI and flow.

## Player Customisation Scene

This scene allows the player to choose the clothing, gender and skin color of her avatar. This scene is initialised and controlled bu the `PlayerCustomisationScenario.cs` script attached to the `GlobObj` game object. The player avatar is retrieved from the save file downloaded from the server. If no savefile is found, the next scene will be the IntroNarrative, and otherwise it continuous to the WorldView scene.


## Intro Narrative Scene

The introduction story for the game is delivered as a slideshow with a voiceover (of the same gender as the avatar). The `IntroNarrativeScenario.cs` script attached to the `GlobObj` game object controls this scene. 

The slides are available at `Assets/Resources/Localisation_Files/XX/IntroNarrativeSlides` and the voice recordings at `Assets/Resources/Localisation_Files/XX/IntroNarrativeRecordings` (only English)

## World view Scene

Main scene of the game that allows the player to walk around talking to characters, and access GhostBook to follow progress and check rewards. Activities can be started from both world and GhostBook. The main scripts in this scene are the following:

* `WorldViewScript.cs`: Controls NPCs walking and interactions with the environment. It takes care of the initialisation.

* `ProgressScript.cs`: Controls the main loop for this scene (and thus the game). It coordinates the interactions between GhostBook and world, unlocks characters and rewards, and launches activities.
	
* `GhostbookManagerLight.cs`:
Class that controls the internal status of GhostBook. 

* `GhostBookDisplay.cs`:
Controls the navigation and GUI display of GhostBook. 
	
## Loading Scene
In order to avoid crashes on when loading and unloading assets, a loading scene is used in between every other scene transition.

## 9 Activity Scenes
Each of the 9 activities available have their own scene. The `GlobObj` of these activities contains a script that inherits from `ILearnRWActivityScenario.cs`, and guarantees that all activities start with a  tutorial and end with a results screen.