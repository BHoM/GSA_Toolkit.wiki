The following outlines what BHoM type that corresponds to each of the GSA types supported

## Elements

|BHoM type | GSA type | Notes |
|-----------|----------|---------|
| Bar  | Beam | For BarFEAType= Flexural| 
| Bar  | Bar| For BarFEAType= Axial| 
| Bar  | Tie| For BarFEAType= TensionOnly| 
| Bar  | Strut| For BarFEAType= CompressionOnly| 
| Node | Node | | |
| MeshFace | Tri3/Quad4 | 3 Nodes - Tri3, 4 Nodes-Quad4  **BHoM class to be depricated** |
| FeMesh | Tri3/Quad4 | While pushing will create one Tri3/Quad4 per face in the mesh | 
| RigidLink | Link | Will create one link element for each  slave node | 
| PanelPlanar | _NotSupported_ | | 

## Properties

|BHoM type | GSA type | Notes |
|-----------|----------|---------|
| Material | Material | See material enums for more details |
| ISectionProperty | Section Property | |
| IProperty2D | 2D Element Property | |
| LinkConstraint | Link Property | |


