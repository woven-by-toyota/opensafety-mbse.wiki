A state machine may generate a signal to itself or to some other state machine. Only those signals sent outward, to some other state machine, are shown on the class collaboration diagram. This sort of interaction is considered the default case and doesn't involve any special arrow notation. So if you see any message name without any kind of arrow associated with it, you can assume it is a signal directed at a state machine.

### Example

[[images/CCD Signals between states.png]]

To verify that this is really the case, you should be able to see each of the above signals appearing as events handled by the destination state machine table. Any event that triggers a transition will also appear on that state machine's diagram as well.

