Welcome to Toyota Research Institute's Open Source Safety MBSE project.

Here we build models of the real world driving environment that are both [platform independent](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Platform-Independent-Models) and [executable](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/Executable-Models). For more information please see the [Medium blog post](LINK) announcing our project.

The entire model set is enclosed under what we call the [Vehicle Guidance Domain](https://github.com/ToyotaResearchInstitute/opensafety-mbse/wiki/The-Vehicle-Guidance-Domain). In our [modeling language](LINK) a 'domain' characterizes a consistent level of abstraction. Vehicle Guidance is concerned with real world things (both static and dynamic) in the driving environment that influence driving choices and behavior. Lane divisions on the road, for example, influence where a vehicle should (and should not) be driving. In general, the immediate driving environment constrains and influences the driver's options.

By modeling this environment we not only establish safe driving choices, we identify unsafe options as well. A soft lane division whose Cross OK attribute is set to true may be crossed safely (traffic permitting) while a hard lane division (physical barrier) may not be safely traversed. This one is fairly obvious, but as we build the models we frequently uncover subtle, but significant, edge cases.

The Vehicle Guidance Domain is partitioned into a set of interconnected subsystems.