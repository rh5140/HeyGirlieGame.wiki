**Make sure file names are correct for implementation**

## Art
* Make sure the sprite mode is set to *Single* (it is Multiple by default)
  * You can change sprite import settings en masse by selecting multiple at once

### Sprites
* Sprites go in Art/Sprites/{CHARACTER}
* To set up character sprites, create a prefab for your character with the Sprite Dictionary script
  * Set up the array in the Inspector based on the [Emote Sprites spreadsheet](https://docs.google.com/spreadsheets/d/1WmhTqcXZ4ta1rNuaHgMIj7v9MTDh04H6dXwO1HXnDOI/edit?gid=0#gid=0)
  * Drag your character sprite prefab under either CharLeftSprite or CharRightSprite in the scene depending on their position
  * See Intro and Cassandra scenes for reference
* When importing new sprites, update the *prefab* so that changes will be reflected in all scenes

![image](https://github.com/user-attachments/assets/4f086264-2d58-41ec-a8c7-f485d520f6fc)


Audio
* Import settings: https://cldn.dev/guides/Unity-Audio-Best-Practices/
* Voicelines go in Audio/Voicelines/{CHARACTER}
* Set up like sprites with an extra VoicelineArrayContainer layer

![image](https://github.com/user-attachments/assets/7900961f-6d57-40c6-be01-756656e4671b)
 
![image](https://github.com/user-attachments/assets/cbd1342d-a063-4cb9-b58e-50bb1c8c3b7e)
