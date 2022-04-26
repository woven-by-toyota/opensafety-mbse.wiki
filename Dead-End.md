Here all Lanes in a Road Segment terminate at the same location and all lane structure disappears.

[[images/lane-reconfiguration/dead-end-10.png]]

### Identifiers

1. LR ID + Road segment

### Attributes

#### Shape

The geometry of a Dead End can be widely varied.  It can be anything from a simple straight line where the Road Segment ends abruptly or it can be circular or any other shape which typically corresponds to a cul de sac. The key difference from a driving perspective is whether or not the Dead End is designed such that a vehicle can plausibly turn around without backing up.  A closed shape corresponds to a linear cutoff whereas an open shape is any open area where a forward turn around is probably achievable.

**Type:** `Open Closed :: [ open | closed ]`
