# New Audio System
Based off of Myceliaudio, it comes with various Commands to make it easier to manage the audio in your game. It already supports things like:
- Separate volumes for music, sfx, ambience and voice
- A configurable Volume Settings Menu
- Seamless transitions between loops
- Playing multiple audio files of the same type on different tracks
  - Makes it easy to do things like crossfade audio, of which we have a demo ready

# Variable Revamps
To reduce overhead (and make things easier to work with), we've added in a new framework for custom variables: Muscariables. They're a lot easier to extend and work with from a coding standpoint. 

# Variable Source Assets (The New Global Variables)
In Fungus, the only way for you to access global variables was to set the scope of one to Global in one Flowchart, then set other variables (of the same name and type) in other Flowcharts to Global. Especially with how careful you have to be with timing, this makes the access a bit limiting. To solve this, we've introduced a new type of ScriptableObject: Variable Source Assets. No matter where a Flowchart is, it can easily access these almost as if they're local to it.
<br><br>
<img width="515" height="549" alt="image" src="https://github.com/user-attachments/assets/7e63bc55-e06b-49aa-b1e9-815e76da0956" />


The only "caveat" is that you have to add each Variable Source Asset to the Amanita Manager prefab's Global Variables list. This way, the system knows which ones you want to have included.
<br><br>
<img width="511" height="435" alt="image" src="https://github.com/user-attachments/assets/71f3c4ec-cd53-4497-8e0b-7f08cb676cd3" />


# New Flowchart Window
We've reimplemented the Flowchart Window in Ui Toolkit. Also revamped the way that variables show up in it, too.
<br><br>
<img width="1319" height="826" alt="image" src="https://github.com/user-attachments/assets/1adde903-3c85-44ed-b69a-6e937e1a2926" />

With this new approach, you can define your own custom variable types as well as how they show up in the Flowchart Window and Inspector.

# New Save System
One much more flexible than the old one. Out of the box, it will support saving and loading the state of Flowcharts, their Blocks' execution, and the states of most variable types. It's easy to extend, and even comes with a custom window to let you decide what gets to hook into the sys. 
<br><br>
<img width="600" height="726" alt="image" src="https://github.com/user-attachments/assets/2eedfa3a-b846-4373-a5f7-89ccc4e7a10a" />


The current working name of this save sys: Marasmius.

# Gamepad-Friendliness
Built-in UI features such as Menus are now gamepad-friendly; even comes with stuff preconfigured! You can now easily make a visual novel that won't break the gamepad-functionality when you click outside a dialogue choice or box.

