For this sprint, the work division is as follows:
* Dialogue between NPCs: Sofía Martín and Sara García. 
* Interaction with objects: Marcos Álvarez and Marcos Matilla.
* Lighting & Main Menu: Marcial Rico.
* Sound Effects: Rubén Pardiño. 
* Mini-games: Marcos Matilla, Sofía Martín, Sara García, Marcial Rico.
* Accusing Menu & Sanity bar: Marcos Matilla, Sofía Martín and Sara García.
* Task Manager & Clues: Sara García.
* Overall controls: Marcos Álvarez.
* **Augmented Reality character view**: Marcos Matilla. See project [here](https://github.com/VendoOpelCorsa/AmongCarsCharacters)


## Dialogue between NPCs ##

In this sprint we have created all the NPC files and sprites needed to have a proper interaction with each character. As of now, you can interact with any of the characters in the scene. You will be able to answer to some of them choosing between 3 responses and keep a small conversation to gather evidence and knowledge about what is going on between the members of the factory. Each of the responses are chosen using the keyboard letters I,O,P or with the gamepad using up, right and left arrows. To talk to characters, you must find and reach them in the scene. There are two round of conversation, meaning when you reach one character the first time it will say one thing and when you reach a second time it will say a different one. This goes on loop so the conversations repeat themselves so the player has a chance of answering all the options provided. 

Technically speaking, new scripts were developed called "Dialogue manager" and "NPC", NPC files, sprites and a canvas (dialogue and response panels, buttons, text and icon) was created and properly sized to fit the screen in VR. The icons are also hand made using Procreate. 

## Interaction with objets ##

Some objects in the factory are relevant to finding out who the killer is. Characters will talk about them but not tell you exactly where they are located. Once you find them, you can interact with them and relevant information will appear on screen. Some of them can also be used in the scene. 

Technically speaking, this required many scripts. The same canvas used for the dialogues with the characters was used here, only hiding the necessary parts (icon and response panel). To interact, you will only have to look straight at them for a second and the information will appear on screen. 

## Sound effects ##

Different sound effects were included in this sprint. We have used a python script to make the character voices when the speak, simulating those of "Animal Crossing". Summing up, as we don't want to make any spoilers, we have included sounds in the outside of the factory, and also in several objects (clocks, cars, water, among many others). Jacinto also makes sounds while walking. Also sound effects were added to the Augmented Reality side project "AmongCarsCharacters". 

## Lighting ##
For the Illumination settings we used some of the different lighting elements native to the Unity Engine. Those have been combined with external Assets in order to provide the scene with the adecuate illumination according to the context. For many of the light sources we used Area Light effects and for the parts that needed a special focus we added Spotlights. The combination of these two creates the illusion of car lights and the industrial lamps. The flaslight that Jacinto uses also is a Spotlight and is controlled by a script that toggles it on and off. This flashlight can fail to boot sometimes since it is suppose to be an old unit and it can fail.

The lighting of the whole scene was also changed in order to reduce visibility and create the sense of being in the dark. The combination of all the factors metioned previously allows us to convey the feeling of being in a thiller adventure setting.

## Main Menu ##
The Main menu is the first screen of the game you can see as soon a you start it. It shows a quick preview of the characters and you can start the main campaign by pressing Start on the gamepad or Right Shift on the editor.

## Mini - Games
### Simon Says
To sync up the generators in the back of the factory, Jacinto must successfully play Simon Says for a total of 4 rounds. He only has one chance to fail, and if he fails his sanity will reduce. 

New canvas and script "Simon" were created, as well as a platform on the ground to start the game. 

### Labyrinth
There is a laptop that contains a Labyrinth, if you solve it all your sanity will come back. Some of the main characters will indicate where it is located. Once you are inside, you can't get out until you finish it. 

A complete new scene was created for this game, and Jacinto can teleport using the spheres scattered around the place. 

### Unlocking Door
To get to the main office you need a key that is placed somewhere in the factory grounds. Once you find it, you can unlock this door and enter the room. 

This is made using a simple script. 

## Task Manager & Clues
Every 5 minutes a message from Naranja will appear on screen. She will be ordering you to go get some work done (mini-games) or give you some clues about where different items are located. It stays on screen for 5 seconds and then disappears. 

This was made creating a new canvas and a simple script. 

## Accusing menu
To win the game, you must make the right accusation using the cellphone. Jacinto must be right when choosing the killer's name and weapon used to kill Verde. If you fail, you lose sanity. If you are right, the game ends. 

A new canvas and script were created. 

## Sanity
Jacinto has a level of sanity, which means he will go crazy as he fails games or accusations. There are 3 chances to fail, meaning there are 3 levels of sanity. Each time you fail, the level goes down. Once Jacinto has no sanity, the game ends. You can see it at the top left of the screen. 

A new canvas and script were created. 

# Augmented Reality side project
We made a side project (will lated be integrated in this one) where you can have a look at all the characters using augmented reality. All of them have an animation assigned, and a personal ID card showing interesting information about them. 

We used Vuforia for this project, the animations were downloaded from Mixamo and all images and characters were hand made. Latest release with .apk linked can be downloaded [here](https://github.com/VendoOpelCorsa/AmongCarsCharacters/releases/tag/2).

***

Will be updated as we work on it! - Total WIP. 

~ _Vendo Opel Corsa_