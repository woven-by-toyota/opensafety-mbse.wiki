Certain classes describe instances with interesting dynamic behavior; An instance comes into existence, participates in relationships and then goes out of existence. We call this a born-and-die lifecycle and we use a state model to formalize this behavior. A perfect example of this is the Driving Lane Change state model in the Ego Subsystem. Here the lane change begins at some point in time, develops a relationship with a target lane and then terminates successfully or unsuccessfully.

Other instances have relatively boring behavior. A Road Segment in the Road Subsystem, for example, is detected and then retained until it is no longer perceived to be relevant in the Ego Vehicle's environment. We do not use state models to manage such routine behavior.

An Executable UML state model consists of two components: a UML state machine diagram and a state table.

### State machine diagram
Here we use standard UML, but we restrict ourselves to the Moore formulation of state machines. It is computationally equivalent to the alternative Mealy formulation with which you might be more familiar.  Here's the difference:
In a Moore state machine, the activity triggered by an event is associated with the destination state. Thus, you enter a state and then immediately execute the activity in that state. In a Mealy state machine, the activity is associated with the transition. So when an event occurs, a transition is selected, the activity on that transition executes leaving the instance in the target state.