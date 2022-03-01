This is the cartographical designation of a Road. With the help of road maps, you can correlate each Road observed by the Ego Vehicle with one of the mapped road names.

### Identifiers
1 Map name + Territory + Country

Official names are chosen as to uniquely identify a Road within a Traffic Territory

### Attributes
#### Map name

This is the official designation of the Road by the Traffic Territory. In many cases it will be identical to the local road name.

Type: Map Designation (such as `CA-1`, `CA-82`)

#### Local name

In many cases a road is shown on a map with a less formal name or sometimes known locally by a different name. This name is not guaranteed to be unique within its Traffic Territory.

_Question: Could there be more than one unofficial name?_

**Type:** Local Road Name (such as `Hwy 1`, `El Camino Real`, `Cabrillo Highway`)

#### Usage category

This describes the overall physical structure and the intended usage of a Road.

_Note: If there is no definitive set of categories, we may need to abstract this out as a modeled class instead of using an enumerated type._

**Type:** Road Usage Category `[ no category | frontage | 2-1 | interstate | freeway | … ]`

