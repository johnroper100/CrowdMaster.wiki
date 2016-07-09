**Note:** After looking at how Massive and Houdini work, I see that they both use a combination of simulation and procedural movement (random translation and rotation).

## Data Storage
### MySQL
- Slow when used with Blender
- Robust
- Support for a lot of data
- External python modules needed

### Text Files (txt, Json, etc...)
- Faster than MySQL
- Hard to sort and view
- Can hold a lot of data

### Variables
- Instant storage within the script
- Uses a lot of ram especially for big simulations

## Simulation Algorithm
### Custom (pathfinding or other)
- Has to be written from scratch
- Better integrated with the add-on

### External library
- Needs a python wrapper
- More mature
- Requires external python modules
- Not as well integrated