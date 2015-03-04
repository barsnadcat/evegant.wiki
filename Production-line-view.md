# Production line view

Is graph: nodes - processes, lines output to input connections

Consists of 3 areas:

1. To the left - list of new production possible to add
2. In center - production line graph with root item to the right
3. At bottom - production status table

Function:

Each node can be manual or automatic.

Manual node run count can be specified
All secondary values updated automatically:
* run count/time
* output count/volume
* inputs count/volume
* total inputs volume
* total outputs volume

Automatic nodes adjust run count by following algorithm:

It is iterative - like excel cyclic formula solving

<http://billmill.org/pymag-trees/>

## Use cases:

### Add new production line

### Extend production line
