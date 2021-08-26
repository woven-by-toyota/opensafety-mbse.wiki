Welcome to Toyota Research Institute's Open Source Safety MBSE project.

Here we build public platform independent, executable environments of the driving environment.

### Platform independent models

By platform independent, we mean that the models are true for any autonomous, semi-autonomous and even any human driven vehicle.

For example, the models express rules such as: the space between two adjacent Lane Divisions constitutes a Lane.  (We use initial caps when we refer to modeled terminology). The models also say that a set of adjacent Lanes flowing traffic in the same direction is called a Conduit and that every Road Segment (in the world!) must be either a Shared Road Segment, a Two Way Road Segment or a One Way Road Segment and that any given Conduit must be in one of the last two types of Road Segment. These are pretty bold statements and, possibly they are incorrect, though we don't think so. Whether you agree with them or not, they represent the driving environment and not the design of any particular driving platform. We have modeled many, many such rules and still have a lot of ground yet to cover.

### Executable models

By executable, we mean that the models can be run just like code. And even translate automatically to code using an open source tool chain.

Our models can be run, just like code. We use a modeling methodology evolved specifically for specifying systems in terms of data, logic, constraints, synchronization and computation. A bit like code, but without the all the complexity introduced in a platform specific implementation. Our language, Executable UML (xUML) keeps the focus on the modeled application rules, with a lean set of rules for model execution. 

For example, we can formalize the stages of a successful single lane change (wait for open space, start signaling, begin maneuver, etc). These steps are platform independent (humans follow them every day, some better than others!). In a driving platform they could be implemented many ways, but the end result of a safe lane change should involve the same stages in the same sequence with varying amounts of time between them, of course.

In fact, the execution rules are so thorough that we can, and do, generate code from our models (C code, in our case) that will sequence through these stages.


Here we will be providing links to various resources to help everyone understand and get the best use of our models.
