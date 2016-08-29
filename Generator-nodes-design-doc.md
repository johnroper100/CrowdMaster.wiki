This page is here to set out ideas for design of the node system for generating agents. Anyone with ideas please pitch in and feel free to add to this document (and/or smother it in questions to get us to better explain things if they aren't clear!).

The goals include:
- Very simply cases should have very simple node trees. The simplest node tree should be three nodes: A agent node, a positioning node, and a generate node.
- Easily allow the procedural adding of variation to the scene.
- Very clear in which order nodes need to be added and how they can be connected. This could be in the way the "Add node" menu is set out (ie from first nodes added to last nodes added) and it can be in the colouring of the node connections (ie start red, then yellow, green, blue etc...).

(NOTE: All the names an exact groupings of nodes discussed below are mainly for demonstration purposes and should probably be thought through more carefully than I have before being implemented)

Proposal:
- The first set of nodes generates agent templates. This will include LOADGROUP, GEOOPTION, LOADBRAIN etc... which all feed into a AGENT node.
- The second set of nodes take agent templates and turn them into lists of templates. For example, one of these nodes (MAKEGROUP?) might take templates and weightings as inputs like "soldier":10 and "captain":1 which would indicate that for every 10 soldiers there is a captain.
- Many of the nodes in the first group could also be applied after the second group. For example, a "SETTAG" node could be added to an individual template (eg. "HP":1 could be added to the soldier while "HP":5 is added to the captain separately) but if a "GROUPSETTAG" node were added after the MAKEGROUP node then all the agents in that group would get the tag (eg. "Human":1).
- The lists of templates would just be another socket type in the graph so it would be possible to pipe groups back into MAKEGROUP nodes. This could allow for a sort of hierarchical layout to the scene. For example, the soldier/captain group from before could then have a "centaur" template added but since the centaur wasn't there when the tags were set it wouldn't have a value of 1 for the tag "Human".
- Then the main part of the generation comes. Nodes for distributing the agents. There might be an RADIUS, FORMATION, FROMMESH, etc... These take templates or template lists and use them to populate the scene. Each of these nodes would have a "generate" button which is the only thing that would cause the agents to be regenerated.

Other ideas:
- Working with a node tree like this will be a very iterative process so each generate node should have some way of keeping track of the agents it generates so that when generate is pressed it removes old versions of the agents.
- When the AGENT node doesn't have inputs there could be search fields in place of inputs which allows you to select groups, brain types, etc. This is so that for simple set ups all you would need is an AGENT and a generate node.
- When setting up the template expressions could be added that aren't evaluated until each time the template is used to create an agent. For example, two pieces of geometry could be plugged into a GEOOPTION/SWITCH node that takes a float value to decide which geometry to use (ie. value>0.5 or value <= 0.5). An expression could be added here like "Random.random()" which is evaluated each time the template is used to create an agent. For example, the geometry could be a round shield and a square shield so in this case half the army would have round shields and half square.
- Not sure how exactly the last one would work technically because we would need some way of knowing what to do to the geometry. Maybe just simply ask for an object in the agent group so that the new geometry can be parented to it? However, it would be helpful to have a way to label parts of the agent to make it easier to do things like adjusting the height of the feet to align to terrain. This could get very complicated very quickly though...

Implementation:
- TODO once I've thought about it a bit more.
- Certain nodes can be created at the start because they are not likely to change. (Object, Group input for example)
- I don't think it will actually be as hard as it might seem. 

Future work:
- The bpy actions attached to each cm action name could be overwritten by a node which would allow the same brain to be used for very different agents (eg. soldier and centaur could have the same brain if centaur had a different mapping of actions so that when it played the "walkCycle" action it actually plays a different one to the soldier despite having the same brain type).
- Eventually the generation nodes could also have an output which could be piped into a SIMULATIONSPACE node (see "Ideas about performance and simplification" page for more details on scene segmentation).

## Implementation
I propose implementing generation nodes using a template system. A template would be an object that given position, rotation and scale values will create an agent(s) when a "build" method is called. Templates can wrap other templates to build up layers where each layer is only simple but the final template can be very sophisticated.

The nodes I think are important and how they fit the template are as follows:
- AGENT - This might take agentGroup, brainType, persistentTags and placeholderGeo. It creates the most basic template which will simply create a single agent at the requested position, rotation and scale. (When a user want to do things like swap props of an agent then a similar system of templates would be used but a parent object is passed instead of pos, rot, scale).
- RANDOM - Takes a template as input. When "build" is called on this template it modifies the given rotation and/or scale values before passing on the request to the template it took as input.
- LIST - Takes a arbitrary number of templates as input and gives each on a number. Each time "build" is called on the template created by this node it randomly selects one of the input templates weighted by the numbers assigned to each input and calls "build" on the chosen template.
- ARRAY (or more generally any way of laying out agents) - Takes a single template as input. For each of the positions that an agent needs to be created it calls "build" on the template given to it with the position and rotation for each.
- GENERATE - Takes any number of templates as input. It has a big button on the node labelled "GENERATE" which when pressed called "build" on all the templates it has been passed.

The only two socket types needed for this would be TEMPLATE and GEOTEMPLATE which should hopefully keep things simple.

For more info on this method of though please see:
https://en.wikipedia.org/wiki/Builder_pattern

##List of nodes
- GEO

  Inputs:
    
        None

  Settings:

        Name of object

  Output:

        GeoTemplate


- GEO_SWITCH

  Inputs:

        GeoTemplate inputs. Always one more input than there are connected. (see PRIORITY logic node for help implementing variable number of inputs).

  Settings:

        Float for each of the inputs to act as probability weighting.

  Output:

        GeoTemplate


- GEO_PARENT

  Inputs:
  
        GeoTemplate Parent

        GeoTemplate Child

  Setting:

         The name of an objected in the parent which the child input will be parented to.

  Output:

        GeoTemplate

- AGENT

  Inputs:

        GeoTemplate Agent geometry

  Settings:

        name of brain type

  Output:
 
        Template


- SWITCH

  Inputs:

        Template inputs. Always one more input than there are connected. (see PRIORITY logic node for help implementing variable number of inputs).

  Settings:

        Float for each of the inputs to act as probability weighting.

  Output:

        Template


- RANDOM

  Inputs:

        Template

  Settings:

        boolean overwrite rotation (as opposed to modifying the rotation)

        vector rotation

        vector rotation varience

        boolean overwrite scale

        float scale

        float scale varience

  Output:

        Template


- LAYOUT

  Inputs:

        Template

  Settings:

        Drop down containing array, in radius, in circle, random, etc... (The rest of the settings depend on the drop down will be similar to current generation script but with out things like agent group or scale because other nodes deal with this).

  Output: 

        Template


- SET_TAG

  Inputs:

        Template

  Settings:

        Tag name

        float tag initial value

  Output:
  
        Template



- GENERATE

  Inputs:

        Any number of templates

  Settings:

        Big "GENERATE" button!

  Outputs:

        None

# Wishlist
1) All object and group search fields should be a node input