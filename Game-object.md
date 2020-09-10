GameObject or simply object is an item of SubSection ID 0 which is located in the Code Section ID 10.
Object has a peculiar structure that allows it to use the [AgentLab scripts](https://github.com/Smartkin/twinsanity-editor/wiki/Game's-script-system-(AgentLab)-operations) and to load the necessary to function resources.
First off every object has a 4 byte bitfield, currently only flags 0x10000000, 0x20000000 and 0x40000000 are known.
0x10000000 - Set if object has loaded instance properties
0x20000000 - Set if the currently being loaded object has instance properties stored
0x40000000 - Set if object contains a set of different resource IDs that are needed to be loaded for object to function
Up next are 5 bytes where each bytes represents the amount of script slots for each resource object can have:
Byte 1 - OGIs
Byte 2 - Scripts
Byte 3 - Objects
Byte 4 - UnkInt32s
Byte 5 - Sounds
The next 3 bytes are there for padding and never set to anything other than 00.
Next come 4 bytes that contain the length of object's name.
Next is object's name.
Next comes a section of the object which contains all the slots and even though the amount of slots are stored in bytes, they are still read sequencially and here are of integer size instead of a single byte. Here's the layout of each slotted resource:
* UnkInt32s
* OGIs
* Anims
* Scripts
* Objects
* Sounds

For the most part all resources in this section are refered to by their slot index and not their recorded ID because often in a slot ID -1(0xFFFF) is recorded to signify that no resource is used for that slot.
In case of Script slots they represent the scripts that execute on a certain event. There are 11 default events that apply to every object, events outside of this range at the moment considered to be custom to the object and can't be set generically for every object.
1. OnSpawn
2. OnTrigger
3. OnDamage
4. OnTouch
5. OnHeadbutt
6. OnLand
7. OnGettingSpinAttacked
8. OnGettingBodyslamAttacked
9. OnGettingSlideAttacked
10. OnPhysicsCollision
11. Unknown

After reading the slots the game checks if object's header has 0x20000000 flag set which indicates that the object has instance properties stored(likely the default properties if an instance of this object is created).
The instance properties contain 2 integers and a list of flags, floats and integers.
Next game checks if object's header has 0x40000000 set which indicates that there are resources that need to be loaded for this object to function.
First a bitfield is read 4 bytes in size but actually only 7 bits are used. Each bit determines whether a certain resource type
* 0x1 - Objects
* 0x2 - OGIs
* 0x4 - Animations
* 0x8 - CodeModels
* 0x10 - Scripts
* 0x20 - Unknown (not a single type of this item(In code Section ID 5) is not recorded in a single existing chunk)
* 0x40 - Sounds

After finishing all that the object can contain a little of [AgentLab](https://github.com/Smartkin/twinsanity-editor/wiki/Game's-script-system-(AgentLab)-operations) data specifically Commands(Type4s).
First the game reads 4 bytes telling how many commands are to be loaded.
After that the game calls the reading function for a Command which recursively calls itself if more Commands are appended.
At the current moment of writing this it is unknown exactly when and under what conditions the Commands are executed.