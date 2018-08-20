# Preamble
Screenwriter has been designed to work in many scenarios where the Game Designer wishes to integrate the story telling of a video game with its gameplay logic, without coupling the story telling into that logic.

This ideal can be achieved through the smart design of Screenwriter object types: Actions, Directions and Branch Conditions. Also, you will sometimes have Scenes with different overall operation requirements, such as Per scene settings, or more complicated branching logic, in which cases you would extend the Act and Branch objects.

## Actions
The workhorse of the plugin. Analogous to a "Line" in Screenplay, these will contain a line of dialogue, references to voice and animation assets, and potentially the logic to execute the features of your game that will play them. Some examples of Actions that you might implement:

* A "Latent" node, using the Latent Action manager of a world, blueprint delay nodes, a timer or binding to an Actor's Event Dispatchers, in order to make the node run for some time before signalling the scene to continue. 
* A Non Player Character (NPC) speaks with Subtitles, Voice and an Animation Montage.
* Move NPCs to predetermined locations (like in Cutscenes).
* Present a list of choices to the Player to change progression through a scene.

## Directions
An event in your Screenplay that can optionally happen alongside any Action. Each Action contains an array of these it can execute alongside its primary action. Some examples:

* Play an Animation
* Trigger Particle Effects
* Begin playing Sequencer "Level Sequences"
* Accept missions (quests), completing tasks, finish missions etc.

## Branch Conditions
Each time you link two Actions together, Screenwriter creates a Branch object for that link. This allows you to specify a set of conditions that must be satisfied in order for the Screenplay to progress down that link. Branch Conditions are the object you will use to check them. Some examples:

* Player has completed a task
* Player has not spoken with a Character before
* Player has a weapon drawn
* Player has at least 10 of an item in their Inventory

## Act
An Act contains all your Actions and Directions that actually perform the scene Logic, however, you may want different kinds of scenes, for example, non-interactive and interactive. To differentiate between the two, you could:
* Create a custom Act object, with an Enumeration of each scene type.

## Branch
Do you have a set of Conditions that you need to always evaluate? Create a custom Branch with these Conditions pre-filled, then use it instead of the base branch type!