# This is about the design of CrowdMaster and BlenderPeople

## Blenderpeople
* Used mysql database to store info
* Processed animation as nla strips on each agent. Any rig worked
* Used a single object named Ground as a ground
* Arbitrary number of Actors
* User-defined Actor types
* Heirarchical, automatic or user-defined command and control
* Ranged attacks
* Actors could be set to attack, defend, march, retreat, mill, regroup, attack area, etc.
* User-defined effectors to simlute the effect on Actors of fire, mud, boulders, force fields, etc.
* Support for Blender's character animation DupliGroups

>I have done a lot of reading on crowd simulation/AI issues, and I have arrived at a slightly different philosophy than most of them. Most of the information I've had given to me concerns itself with the accurate representation of crowd dynamics. I'm not so into that. As an artist, I'm more interested in giving the illusion of reality. Movie makers do not produce things on the screen as they are in real life. They produce them as we are used to seeing them, so that the illusion of life is created. In designing and coding Blender People, this notion has been my guide. I don't really care if Blender People can be used to simulate crowd reaction to a bomb going off inside a building so that architects can more effectively plan disaster escape plans. All I care about is that it looks good. If that requires complex maths and accurate simulation of human behavior, then that's where the project will head. But so far it hasn't.

## CrowdMaster
* Uses mysql to store info
