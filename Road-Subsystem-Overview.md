Define 'road'. We're all experts in autonomous driving. Surely we all know what a road is, right?

Or maybe, just maybe, we all have wildly or, worse yet, _subtly_ different definitions depending on what sort of problem we are focused on at the moment.

Forgetting about your particular algorithm or area of focus, there surely must be some fundamental real-world concepts... things in the driving environment in addition to road, like lane, lane division, median and so forth that we can all agree on. In fact, the names aren't so important, but the concepts are. The three sides of a triangle can be equally well described with a2 = b2 + c2 and b2 = d2 + q2. It's good to agree on names, but much more important to agree on the elements. Our models propose both names and semantics. We are primarily concerned with the semantics, but we need the names to have a conversation.

The Road Subsystem consists of a single class model (class diagram plus written descriptions). It describes the fundamental structure of the roadway: lanes, lane divisions, road segments, road edges, conduits (traffic flow), etc.

The Road Subsystem is focused on defining just what a “road” really is. What are the fundamental components necessary to precisely describe the Roads we observe in the real world? This model then sets the stage for exploring more complex aspects such as intersections, lane turns, crosswalks and so forth which we do in the adjacent subsystems.

What is a Road? This subsystem intends to resolve the question. Defines overall road structure and elements such as lane types and driving flow. Where you can and cannot drive, basically.