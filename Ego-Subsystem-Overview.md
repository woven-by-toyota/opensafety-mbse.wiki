The Ego Subsystem models both the Ego Vehicle's general context (is it on the road or is it in a parking lot?) as well as the dynamic relationships necessary to characterize a specific maneuver.

How do we establish the difference between an Ego Vehicle that is on the road vs. off-road? By formalizing relationships to certain elements defined in the [Road Subsystem](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Road-Subsystem-Overview)!

When the Ego Vehicle performs a high level maneuver, such as a lane change or an intersection approach (or even both simultaneously) it develops relationships with key elements in the immediate driving environment. In the case of a lane change, these elements are defined in the Road Subsystem above. These relationships persist until the maneuver completes in success or failure. Those relationships and their behavior is modeled here.

Here we model relationships between the Ego Vehicle to the driving environment. Since the Ego Vehicle is typically in motion, these are dynamic relationships, continually created and deleted as the vehicle travels along.