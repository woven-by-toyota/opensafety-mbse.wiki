If the current Intersection is signalized, this Driving Lane will be matched 
with a dynamic signaling system, such as a traffic light, which provides 
information about proceeding, protected and forbidden turns.

### Identifiers

1. Road segment + Inside division

### Attributes

#### Entry signal

That aspect of the traffic signal indicating permission to enter the
intersection. In some regions the prep-go signal is used which indicates that a
go signal is imminent.

**Type:** Intersection Entry Signal

#### Open

Whether or not it is legal to enter the Intersection.  (Derived from the Entry
Signal) This attribute has been abstracted since many behaviors will be
primarily dependent on this value.

**Type:** Boolean
