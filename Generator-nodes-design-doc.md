This page is here to set out ideas for design of the node system for generating agents. Anyone with ideas please pitch in and feel free to add to this document (and/or smother it in questions to get me to better explain if things aren't clear!).

The goals include:
- Very simply cases should have very simple node trees. For a scene with many identical agents maybe 2-3 nodes should be the target?)
- Easily allow the procedural adding of variation to the scene.
- Very clear in which order nodes need to be added and how they can be connected. This could be in the way the "Add node" menu is set out (ie from first nodes added to last nodes added) and it can be in the colouring of the node connections (ie start red, then yellow, green, blue etc...).

(NOTE: All the names an exact groupings of nodes discussed below are mainly for demonstration purposes and should probably be thought through more carefully than I have before being implemented)

Proposal:
- The first set of nodes generates agent templates. This will include LOADGROUP, GEOOPTION, LOADBRAIN etc... which all feed into a TEMPLATE node.
- The second set of nodes take agent templates and turn them into lists of templates. For example, one of these nodes (MAKEGROUP?) might take templates and weightings as inputs like "soldier":10 and "captain":1 which would indicate that for every 10 soldiers there is a captain.
- Many of the nodes in the first group could also be applied after the second group. For example, a "SETTAG" node could be added to an individual template (eg. "HP":1 could be added to the soldier while "HP":5 is added to the captain separately) but if a "GROUPSETTAG" node were added after the MAKEGROUP node then all the agents in that group would get the tag (eg. "Human":1).
- The lists of templates would just be another socket type in the graph so it would be possible to pipe groups back into MAKEGROUP nodes. This could allow for a sort of hierarchical layout to the scene. For example, the soldier/captain group from before could then have a "centaur" template added but since the centaur wasn't there when the tags were set it wouldn't have a value of 1 for the tag "Human".
- Then the main part of the generation comes. Nodes for distributing the agents. There might be an RADIUS, FORMATION, FROMMESH, etc... These take templates or template lists and use them to populate the scene. Each of these nodes would have a "generate" button which is the only thing that would cause the agents to be regenerated.

Other ideas:
- Working with a node tree like this will be a very iterative process so each generate node should have some way of keeping track of the agents it generates so that when generate is pressed it removes old versions of the agents.
- When the template node doesn't have inputs there could be search fields in place of inputs which allows you to select groups, brain types, etc. This is so that for simple set ups all you would need is a template and a generate node.
- When setting up the template expressions could be added that aren't evaluated until each time the template is used to create an agent. For example, two pieces of geometry could be plugged into a GEOOPTION/SWITCH node that takes a float value to decide which geometry to use (ie. value>0.5 or value <= 0.5). An expression could be added here like "Random.random()" which is evaluated each time the template is used to create an agent. For example, the geometry could be a round shield and a square shield so in this case half the army would have round shields and half square.
- Not sure how exactly the last one would work technically because we would need some way of knowing what to do to the geometry. Maybe just simply ask for an object in the agent group so that the new geometry can be parented to it? However, it would be helpful to have a way to label parts of the agent to make it easier to do things like adjusting the height of the feet to align to terrain. This could get very complicated very quickly though...

Implementation:
- TODO once I've thought about it a bit more.
- Certain nodes can be created at the start because they are not likely to change. (Object, Group input for example)
- I don't think it will actually be as hard as it might seem. 

Future work:
- The bpy actions attached to each cm action name could be overwritten by a node which would allow the same brain to be used for very different agents (eg. soldier and centaur could have the same brain if centaur had a different mapping of actions so that when it played the "walkCycle" action it actually plays a different one to the soldier despite having the same brain type).
- Eventually the generation nodes could also have an output which could be piped into a SIMULATIONSPACE node (see "Ideas about performance and simplification" page for more details on scene segmentation).