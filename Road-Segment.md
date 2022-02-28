A chunk of road uninterrupted by any Intersection or Road departure is a Road Segment. This means that at an upcoming Intersection, the Ego Vehicle’s Road Segment will end and one or more other Road Segments will emerge from each Intersection outlet.

This abstraction is necessary so that we can establish the left and right sides of the Road from the perspective of the Ego Vehicle. Without Road Segments we could reach contradictory answers.  Consider the example below:

[[images/road-subsystem/road-segment-10.png]]

From the perspective of an Ego Vehicle facing multiple forking Roads, as shown below, Road Segments make it possible to establish clear left-right boundaries for all perceivable Roads.

[[images/road-subsystem/road-segment-20.png]]

### Identifiers

1. ID

### Attributes

#### ID

Each Road Segment is assigned a unique ID upon detection.

**Type:** Road ID based on Nominal type

#### Grade

The detected or marked grade of this Road Segment indicating its slope immediately up ahead.

**Type:** Road Grade

#### Pavement

The category of surface material detected immediately up ahead.

_Note: The Lane Reconfiguration Subsystem will capture distances further ahead where there are changes in the surface material as well as other sequential changes to Road Segment properties._

**Type:** Surface Material

#### Condition

The overall quality of the surface.

**Type:** Surface Condition

#### Width

The average distance between the left and right boundaries from the front of the Ego Vehicle to some predetermined distance forward.

**Type:** Distance

#### Weathering

The effect of weather on the road surface such as icy, wet, dry and so forth.

**Type:** Surface Weather
