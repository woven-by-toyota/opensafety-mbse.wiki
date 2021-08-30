The Ego Subsystem models both the Ego Vehicle's general context (is it on the road or is it in a parking lot?) as well as the dynamic relationships necessary to characterize a specific maneuver.

#### General context

How do we establish the difference between an Ego Vehicle that is on the road vs. off-road? By formalizing relationships to certain elements defined in the [Road Subsystem](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Road-Subsystem-Overview)!

#### High level maneuver

When the Ego Vehicle performs a high level maneuver, such as a lane change or an intersection approach (or even both simultaneously), it develops relationships with essential elements in the immediate driving environment. In the case of a lane change, these elements happen to be defined in the [Road Subsystem](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Road-Subsystem-Overview). These relationships persist until the maneuver completes in success or failure.

#### Context and maneuver

Say, for example, that the Ego Vehicle is in a Driving Lane. We model this context as a Traveling Ego Vehicle which is formalized by relating an On Road Ego Vehicle with a Driving Lane where it is traveling. This modeled relationship establishes the overall context. To change lanes, the Traveling Ego Vehicle now relates to an adjacent Driving Lane.
