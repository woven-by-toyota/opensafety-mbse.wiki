This is a contiguous area within a Country that defines a set of uniform traffic policies. Chief among these is the left or right handedness of the traffic flow.

You might assume that the side that you drive on is determined by Country, but this is not always the case. Gibraltar, for example, is a British overseas territory were they drive on the right side of the road!

_Note: We could tweak the meaning of Country to include Gibraltar as a distinct instance. But can we apply that trick everywhere in the world? Rather than worry about that, it is easier to just abstract Country and Traffic Territory separately with the common case being that they are one and the same._

### Identifiers

1. Name + Country

### Attributes

#### Name

This is a descriptive name for the purpose of unique identification within a Country. `Virgin Islands`, for example.

**Type:** Territory Name

#### Traffic Orientation

Defines the flow of traffic within the entire Traffic Region. In the continental USA traffic is right handed but in the US controlled Virgin Islands, traffic is left handed.

**Type:** Side `:: [ left | right ]`

