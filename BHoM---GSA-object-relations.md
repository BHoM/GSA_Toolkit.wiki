The following outlines what BHoM type that corresponds to each of the GSA types supported

## Elements

|BHoM type | GSA type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Bar  | Beam | For BarFEAType= Flexural| <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| Bar  | Bar| For BarFEAType= Axial|  <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| Bar  | Tie| For BarFEAType= TensionOnly|   <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| Bar  | Strut| For BarFEAType= CompressionOnly|   <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| Node | Node | |  <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| MeshFace | Tri3/Quad4 | 3 Nodes - Tri3, 4 Nodes-Quad4  **BHoM class to be depricated** |  <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| FeMesh | Tri3/Quad4 | While pushing will create one Tri3/Quad4 per face in the mesh |  <ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| RigidLink | Link | Will create one link element for each  slave node |  <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| PanelPlanar | _NotSupported_ | |   <ul><li>[ ] Read </li><li>[ ] Write </li></ul> |

## Properties

|BHoM type | GSA type | Notes |
|-----------|----------|---------|
| Material | Material | See material type for more details |
| ISectionProperty | Section Property | |
| IProperty2D | 2D Element Property | |
| LinkConstraint | Link Property | |

## Material type

For the MaterialType enum the following type in GSA will be used:

|BHoM MaterialType | GSA Material Type | Notes |
|-----------|----------|---------|
| Aluminium | Aluminium | |
| Steel | Steel | |
| Concrete | Concrete | |
| Timber | Wood | |
| Rebar | N/A | When read out non supported types will default to steel|
| Tendon | N/A | When read out non supported types will default to steel|
| Glass | Glass | |
| Cable | N/A | When read out non supported types will default to steel|

## Loading

|BHoM Type | GSA  Type | Notes |
|-----------|----------|---------|
| Loadcase | Load case | |
| LoadCombinations | Analysis Task + Analysis Case | Will create one Analysis Task [of a specified type](https://github.com/BuroHappoldEngineering/GSA_Toolkit/wiki/GSA-specific-adapter-features#load-combination-type) with one Analysis Case in it, matching the combination in the BHoM case. |
| GravityLoad | Gravity Load | |
| PointForce | Node Load | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector|
| PointDisplacement | Applied Displacement | Will create one load per each non-zero component in the Translation Vector and the same for the Rotation vector|
| PointAcceleration | _Not Implemented_ ||
| PointVelocity | _Not Implemented_ ||
| BarUniformlyDistributedLoad | Beam load - Uniform | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector|
| BarVaryingDistributedLoad | Beam load - Tri-Linear | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector|
| BarPointLoad | Beam load - Point | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector|
| BarPrestressLoad | Beam Pre-stress | Offsets will be ignored, not yet implemented|
| BarTemperatureLoad | Beam Thermal | Only uniform temperature supported |
| AreaUniformalyDistributedLoad | Face load - uniform | Will create one load per each non-zero component in the Pressure Vector |
| AreaTemperatureLoad | _Not Implemented_ ||

## Results

|BHoM Type | GSA  Type | Default Axis |Notes |
|-----------|----------|---------|--------|
| NodeReaction | Nodal Result - Reaction | Global | |
| NodeDisplacement | Nodal Result - Displacements | Global | |
| BarForce | Beam Forces and Moments | Local | |
| BarDeformation | Beam Displacements | Local | |
| BarStress | Beam Stresses | Local | |
| BarStrain | Beam Strains | Local | |
| MeshResults | _Not Implemented_ | - | Mesh results not yet implemented |
| GlobalReactions | Total Reactions | Global | Will be taken as the sum of the reactions at Restraints, Spring Supports, Ground Springs and Soild Supports |
| ModalDynamics | Global Results - Dynamic Summary | - | |
