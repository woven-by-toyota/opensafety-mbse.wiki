
The Ego Subsystem models both the Ego Vehicle's general context (is it on the road or is it in a parking lot?) as well as the dynamic relationships necessary to characterize a specific maneuver.

#### General context

How do we establish the difference between an Ego Vehicle that is on the road vs. off-road? By formalizing relationships to certain elements defined in the [Road Subsystem](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Road-Subsystem-Overview)! For example, an Ego Vehicle on a Road (relationship R150) is, by definition, an On Road Ego Vehicle. If it is in a Driving Lane (relationship R151) it is defined as a Traveling Ego Vehicle with an Active Driving Lane.

#### High level maneuver

When the Ego Vehicle performs a high level maneuver, such as a lane change or an intersection approach (or even both simultaneously), it develops additional relationships with elements in the immediate driving environment. In the case of a lane change, these elements happen to be defined in the [Road Subsystem](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Road-Subsystem-Overview).

For example, our Traveling Ego Vehicle is assigned a target Driving Lane (relationship R157). This relationship is manifested as the Multi Lane Maneuver class. An instance of this class comes into existence and then executes each necessary Driving Lane Change until either the target is attained, in which case the target lane becomes the new Active Driving Lane, or it fails in one of numerous scenarios. In either case, the Multi Lane Maneuver instance terminates (deletes itself) upon completion.

Since the Ego Vehicle is typically in motion, it is continually developing relationships in this manner. Note however, that the avialable relationships depend entirely on the immediate driving environment.

#### Early release scope
In this early release of our driving environment models, the Multi Lane Change Maneuver is the only available behavior. But stay tuned, since signalized intersection traversal is coming up next!



### Class Model

_tri.guidance.ego.td.1a / Leon Starr / Version 1.6.0 / 2021-4-15_

Subsystem range: 150-199 (for numbering relationships on class diagram)

#### [Class Diagram](https://github.com/ToyotaResearchInstitute/opensafety-mbse/blob/main/vehicle-guidance-domain/ego-subsystem/class-model/ego_subsystem_class_diagram_mlm.pdf)

##### Class descriptions

+ [[Barrier Type]]
+ [[Bidirectional Lane]]
+ [[Center Turn Lane]]
+ [[Conduit]]
+ [[Country]]
+ [[Dedicated Bike Lane]]
+ [[Division Transition]]
+ [[Driving Lane]]
+ [[Driving Lane Order]]
+ [[End of Lane]]
+ [[Exclusion Lane]]
+ [[Flow Separator]]
+ [[Forward Paired Conduit]]
+ [[Hard Division Transition]]
+ [[Inside Shoulder]]
+ [[Island]]
+ [[Known Map Road]]
+ [[Lane Arrangement]]
+ [[Lane Division]]
+ [[Lane]]
+ [[Lateral Lane Boundary]]
+ [[Left Road Edge]]
+ [[Median]]
+ [[One Way Road Segment]]
+ [[Paired Conduit]]
+ [[Parking Lane]]
+ [[Restricted Driving Lane]]
+ [[Reverse Paired Conduit]]
+ [[Right Road Edge]]
+ [[Road]]
+ [[Road Edge]]
+ [[Road Map Specification]]
+ [[Road Segment]]
+ [[Shared Road Segment]]
+ [[Shared Single Road Lane]]
+ [[Shoulder Lane]]
+ [[Soft Division Transition]]
+ [[Start Of Lane]]
+ [[Traffic Territory]]
+ [[Two Way Road Segment]]
+ [[Unidirectional Lane]]
+ [[Unpaired Conduit]]
+ [[Unrestricted Driving Lane]]

##### Relationship descriptions

+ [[R1]]
+ [[R2]]
+ [[R3]]
+ [[R4]]
+ [[R5]]
+ [[R6]]
+ [[R7]]
+ [[R8]]
+ [[R9]]
+ [[R10]]
+ [[R11]]
+ [[R12]]
+ [[R13]]
+ [[R14]]
+ [[R15]]
+ [[R16]]
+ [[R17]]
+ [[R18]]
+ [[R19]]
+ [[R20]]
+ [[R21]]
+ [[R22]]
+ [[R23]]
+ [[R24]]
+ [[R25]]
+ [[R26]]
+ [[R27]]
+ [[R28]]
+ [[R29]]
+ [[R30]]
+ [[R31]]
+ [[R32]]
+ [[R33]]
+ [[OR34]]
+ [[R35]]
+ [[R36]]
+ [[OR37]]
+ [[R38]]
+ [[R39]]
+ [[R40]]
+ [[R41]]
+ [[OR42]]
+ [[R43]]

---


