Welcome to Toyota Research Institute's Open Source Safety MBSE project!

Here we are building reference models of the real world driving environment. These models cover roads, lanes, crosswalks, intersections, traffic, weather—essentially all of the large scale elements encountered by an autonomous vehicle as it drives along.

The models being developed and shared on this site are not machine learning models.

Rather, they serve as a human readable safety reference that may be used to validate the machine learning and other design elements in any given driving platform.

Our models are created by systematic human analysis of the driving environment with an eye toward establishing a detailed semantic model (vocabulary) for defining all of the components, and the real world logic and policies that define a roadway, intersection, parking lot and so forth. We then layer macro level driving behaviors on top of these environmental models to describe how safe and legal behaviors should progress relative to the environmental elements.

Since these models are not part of any specific autonomous software design we are able to share them with the autonomous and functional safety community. In fact, we look forward to collaborating with these communities to improve and extend these models and make them as widely useful as possible.


 that are both [platform independent](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Platform-Independent-Models) and [executable](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Executable-Models). For more information please see the [Medium blog post]() announcing our project.

If you are new to Model Based Systems Engineering (MBSE) or curious as to how we are applying MBSE principles to projects within TRI, watch [this video](https://www.youtube.com/watch?v=NxzrRSCcTPA).

Another good start before diving in is the series of short videos listed at the bottom of the [[Road Subsystem]] overview page.

If you want to go straight to the model content, start here for a [content overview](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Content-Overview).

### The Vehicle Guidance Domain

The entire model set is enclosed under what we call the [Vehicle Guidance Domain](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/The-Vehicle-Guidance-Domain). In our language (Executable UML) a 'domain' characterizes a consistent level of abstraction. Vehicle Guidance is concerned with real world things (both static and dynamic) in the driving environment that influence driving choices and behavior. Lane divisions on the road, for example, influence where a vehicle should (and should not) be driving. In general, the immediate driving environment constrains and influences the driver's options.

### Modeling the real world driving environment

By modeling this environment we not only establish safe driving choices, we identify unsafe options as well. A soft lane division whose Cross OK attribute is set to true may be crossed safely (traffic permitting) while a hard lane division (physical barrier) may not be safely traversed. This one is fairly obvious, but as we build the models we frequently uncover subtle, but significant, edge cases.

### Subsystem breakdown

The Vehicle Guidance Domain is partitioned into a set of [interconnected subsystems](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Content-Overview). Some of these have been modeled and included in this release, some are modeled and soon to be released while others are planned. Our focus has been on the fundamental driving elements so that we can combine them, like semantic legos, to define more complex structures.

### Open source collaboration

One of the reasons that we open-sourceing our modeling effort is to encourage collaboration so that we can make faster progress across the currently unmodeleled elements of the driving environment. We're starting out small, but we look forward to scaling up through community collaboration. Feel free to initiate dialog in our [discussion group](https://github.com/ToyotaResearchInstitute/opensafety-mbse/discussions) if you have questions, comments or wish to collaborate on some level.

### Our modeling language

The models are developed using Executable UML (Unified Modeling Language). It is a mature modeling language supported by a variety of open source tools. Whereas 'UML' refers only to diagram notation, our particular usage (modeling process, execution semantics, etc) has its roots in the Shlaer-Mellor methodology. We'll do our best in this wiki to explain the language enough for model review, but if you want to dive deep we've provided a list of [resources](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Resources).