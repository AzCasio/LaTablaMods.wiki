Using the Blueprint has been made as easy as possible. It uses a "features" system based on a "don't pay for what you don't use" idea.

## The basics:
All blueprint based apps use a similar set of functions (initialize, update, prepareToDraw and draw) in which you can write your code and use the features you have chosen.
The shapes and features folders don't need any modification but feel free to modify them if you feel confident.

## Basic usage:
* The first step would be to replace every occurence of "BlueprintWorld" in the BlueprintWorld.cpp, BlueprintWorld.h and files in /Features. Don't forget the two file names.

* Now you can start thinking about your app. First in YourWorld.h  at /*###FEATURES###*, uncomment the isUsing for the features you need. More detail is given about each one lower on this page.

* You can now proceed to filling up the basic functions in YourWorld.cpp (initialize, update, prepareToDraw and draw) with your own code and functions offered by the features (see documentation).

## The features
Warning: this is still work in progress, some of those aren't implemented yet.

### Visible
Simply makes your world visible to the app. You probably want to use this one.

### Xml
Imports settings from an xml file in Documents/LaTabla/game-settings/yourWorld.xml, you can check out the other world files to make your own. To load settings fill setParams() with lines like: getXml(xml,"myParentNode/myChildNode", myVariable); myVariable being the variable where you retrieve the value.

### Assets
Not implemented yet.

### Mouse
Enables the mouseClick() event that you can fill up and some mouse related functions.

### Contours
Contours are the outlines of detected objects on the table. This enables their detection, some drawing functions as well as a basic input using squares. All contours are in the list called mContours.

### Physics
A basic physics sim for the shapes feature. This is a slightly modified code from the original apps like ballWorld or pongWorld. All you need to do here is to call updatePhysics() in the update function and your shapes should bounce around.

### Vision
The use of the camera, mainly used by contours. You probably don't need to touch that. Should be merged with the contours feature in the future.

### User Settings
Allows access to the main user settings xml file. You probably don't need to touch that. Should be merged with something else in the future.

### Orientation
To be used if your app needs an up vector (ex, for gravity). This allows you to set it through the UI (little blue circle next to camera selection).

### Keyboard
Same as mouse, enables keyUp and keyDown event-functions that should be filled up with you own code. Note that the event parameter holds information about the key pressed.

### Time
Gives access to basic time related functions, useful for creating timers, delays or getting play-time.

### Gamepad
Same as keyboard, not tested yet!

### Sound
Not implemented yet!

### Shapes
Used to spawn "shapes" in the world. Currently has balls and squares but adding shapes shouldn't be to hard (check out classes in /Shapes).

### Gestures
Allows recognition of three main gestures (see [google docs report](https://docs.google.com/document/d/1RSjW8uPaJfedGtdxcZM92r32wX5poDTn0cnHKXihFIg/edit?usp=sharing) for pictures), called W, V and O. Detected gestures are stored in wGestures, vGestures and oGestures and wDetected, vDetected and oDetected are flags set to true upon detection.
