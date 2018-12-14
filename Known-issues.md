For general issues identified and planned to be fixed see [the issue page](https://github.com/BuroHappoldEngineering/GSA_Toolkit/issues).

There are some known limitations with the GSA object model that might make some information get lost when pushing to the software. The known limitations are outlined below.

It is important that **all unique** section properties and materials, have a **unique name**, to be able to push all objects to GSA. Objects with the same name will be treated as the same object.

### Node
No known issues. [Node constraints](#Node-Constraints) below

### Bar
No known issues. [Bar releases](#Bar-Releases), [materials](#Materials) and [Section properties](#Section-Properties) below

### Panel
_Not supported_

### FEMesh
Meshes pushed to GSA will be converted to objects with only one mesh face each. This is a limitation due to how GSA is handling 2d elements.  
FEMeshes must have a [surface property](#Surface-Properties) assigned to be pushed sucessfully.

### Materials
Missing properties:
- CompressiveYieldStrength
- TensileYieldStrength
- StrainAtYield
- DryDensity

### Section Properties
[Refer here](https://github.com/BuroHappoldEngineering/GSA_Toolkit/wiki/BHoM---GSA-object-relations#section-properties) for some more details.
Missing properties:
- Corner, toe and fillet radii
- Weld size
- Reinforcement (On concrete sections)

Limitations:
- Area and other related constants might get slightly changed due to the above mentioned missing radii and weld size properties

### Surface Properties
Limitations:
- PanelType (Always set to 'Slab' on read)

### Node Constraints
Missing properties:
- Name  

Limitations:
- Translation and Rotation (X, Y, Z) DOF type is set to 'spring' or 'fixed' only. All other constraints ('damped', 'springPositive' etc.) will all be set to 'spring'.

### Bar Releases
Missing Properties:
- Name of release, Name of release.StartRelease and release.EndRelease  

Limitations:  
- Translation and Rotation (X, Y, Z) DOF type is set to 'spring' or 'fixed' only. All other constraints ('damped', 'springPositive' etc.) will all be set to 'spring'.

### Rigid Links
No known issues