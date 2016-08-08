Simplifications/workflow options:

- Input node - Pop up helper. To the right of the input dialogue there could be a small button which when pressed gives options for common input tasks. Once selected the appropriate text is automatically appended to the input field.

- Input node - Drop downs for everything. One drop down to begin with which once selected creates another drop down with the available functions for the first option. For example, option ("Sound", "Formation", ...). If Formation is selected then another option appears for entering the name of a frequency. Then a last drop down with ("dz", "dx", "dist"). Advantages: May execute faster, much clearer for the user. Disadvantages: Lots of extra work getting channels to publish what functions are available, I don't know if it's possible to dynamically create the contents of drop down menus so all possible drop downs may have to be added as properties, Python can't be used to adjust the result (eg. "State.speed + 2").

- Graph node - Add a float property which simply multiplies the output. I think this could potentially cut down on the number of nodes needed for common tasks because map nodes usually only have he last value different to the default which is equivalent to just multiplying by a constant.

- Channel set nodes - Create nodes for setting things like sound and formation tags. 

Performance/efficiency:
- Multi threading - Massive undertak ing but to be really useful we kind of need this. Target for a later version but if making changes to the simulation code it would be good to keep this in the back of our minds when designing new parts.

- Scene segmentation - Allow sections of a scene (maybe sectioned by brain type) to be simulated and then "frozen". "Frozen" agents don't get re-simulated when "Start Simulation" is pressed but may (or may not) be included in the simulation of other agents (ie. tags are remembered for each agent and updated each frame but the animation isn't changed). Benefits: Artist should be able to work on a small section of the scene with quick (relatively) re-simulation times, if you're happy with a particular bit of the scene you can "freeze" it and then continue to adjust settings for other agents. 
Question. What does everyone thing about writing elements of the simulation data to cache files on disk rather than using custom properties in blender. Advantageous because we can store only the datavwe want and in a very efficient way. Disadvantages are that if the blend is moved you loose the cache. For example, the tags accosiated with each agent each frame could be stored in a binary file when using this "freezing" feature. 

This could work. Maybe we could have an option to use this over the other method and when enabled, the user can select the path were the cache is stored.

- Impliment a way to optimize the keyframes during or after the simulation to keep file sizes down. The animation may not be as accurate, but for background characters or non-closeups this would help immensely. In some cases (eg moving straight forwards at a constant rate) we can remove keyframes without changing the animation at all.