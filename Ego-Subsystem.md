
The Ego Subsystem models both the Ego Vehicle's general context (is it on the road or is it in a parking lot?) as well as the dynamic relationships necessary to characterize a specific maneuver.

#### General context

How do we establish the difference between an Ego Vehicle that is on the road vs. off-road? By formalizing relationships to certain elements defined in the [Road Subsystem](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Road-Subsystem-Overview)! For example, an Ego Vehicle on a Road (relationship R150) is, by definition, an On Road Ego Vehicle. If it is in a Driving Lane (relationship R151) it is defined as a Traveling Ego Vehicle with an Active Driving Lane.

#### High level maneuver

When the Ego Vehicle performs a high level maneuver, such as a lane change or an intersection approach (or even both simultaneously), it develops additional relationships with elements in the immediate driving environment. In the case of a lane change, these elements happen to be defined in the [Road Subsystem](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Road-Subsystem-Overview).

For example, our Traveling Ego Vehicle is assigned a target Driving Lane (relationship R157). This relationship is manifested as the Multi Lane Maneuver class. An instance of this class comes into existence and then executes each necessary Driving Lane Change until either the target is attained, in which case the target lane becomes the new Active Driving Lane, or it fails in one of numerous scenarios. In either case, the Multi Lane Maneuver instance terminates (deletes itself) upon completion.

Since the Ego Vehicle is typically in motion, it is continually developing relationships in this manner. Note however, that the avialable relationships depend entirely on the immediate driving environment.

#### Early release scope
In this early release of our driving environment models, the Multi Lane Change Maneuver is the only available behavior. But stay tuned, since signalized intersection traversal is coming up next!


### Subsystem Workbook

Both the class and state models are condensed in the [Ego Subsystem Workbook](https://github.com/ToyotaResearchInstitute/opensafety-mbse/blob/main/vehicle-guidance-domain/ego-subsystem/egoVehicle-subsystem-workbook.pdf).

For quick reference and easy browsing, we have included links to the class model elements below.


### Class Model

_tri.guidance.ego.td.1a / Leon Starr / Version 1.6.0 / 2021-4-15_

Subsystem range: 150-199 (for numbering relationships on class diagram)

#### [Class Diagram](https://github.com/ToyotaResearchInstitute/opensafety-mbse/blob/main/vehicle-guidance-domain/ego-subsystem/class-model/ego_subsystem_class_diagram_mlm.pdf)

##### Class descriptions

+ [[Active Driving Lane]]
+ [[Driving Lane Change]]
+ [[Ego Vehicle]]
+ [[Lane Change Behavior Specification]]
+ [[Multi Lane Maneuver]]
+ [[Non Traveling Ego Vehicle]]
+ [[On Road Ego Vehicle]]
+ [[Personality]]

##### Relationship descriptions

+ [[R150]]
+ [[R151]]
+ [[R152]]
+ [[R153]]
+ [[R154]]
+ [[R156]]
+ [[R157]]
+ [[R158]]



---


