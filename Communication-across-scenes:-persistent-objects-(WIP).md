* `Ac_Common/Code/Business Objects/PersistentObjMang`

This class is used to create a game object that is persistent across scenes. c manages persistent information across game scenes. The static method getInstance() creates the persistent object and/or returns a reference, making sure that a single instance exists. Game objects with that object as a parent or regular objects stored through the `DatastoreScript` component will be accessible when loading a new scene.

* `Ac_Common/Code/Scripts/DatastoreScript`

This class is used to carry objects across scenes.
