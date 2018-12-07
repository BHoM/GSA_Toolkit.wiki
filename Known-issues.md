# Known issues and limitations
For general issues identified and planned to be fixed see [the issue page](https://github.com/BuroHappoldEngineering/GSA_Toolkit/issues).

There are some known limitations with the GSA object model that might make some information get lost when pushing to the software. The known limitations are outlined below.

### Materials
Missing properties:
- CompressiveYieldStrength
- TensileYieldStrength
- StrainAtYield
- DryDensity
<!-- - DampingRatio
- Type (MaterialType) -->

### Section Properties
[Refer here](https://github.com/BuroHappoldEngineering/GSA_Toolkit/wiki/BHoM---GSA-object-relations#section-properties) for some more details.
Missing properties:
- Corner radii
- Fillet radii
- Toe radii
- Weld size

For concrete sections:
- Reinforcement
- CentreY, CentreZ

### Node Constraints
Missing properties:
- Name
- Translation and Rotation (X, Y, Z) constraint type is returned as 'spring' or 'fixed' only. ('damped', 'springPositive' etc. will all be returned as 'spring')

### Releases
- Translation and Rotation (X, Y, Z) realease type is returned as 'spring' or 'fixed' only. ('damped', 'springPositive' etc. will all be returned as 'spring')
- Name of release, Name of release.StartRelease and release.EndRelease

### FEMesh
Meshes pushed to GSA will be converted to meshes with only 1 Face. You can read more on the [GSA object relations page.](https://github.com/BuroHappoldEngineering/GSA_Toolkit/wiki/BHoM---GSA-object-relations#elements)  
Must have a property2D to be pushed.

### Property2d
Missing properties:
- PanelType (Only returned as 'Slab')