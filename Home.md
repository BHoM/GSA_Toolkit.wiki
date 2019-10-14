The GSA_Toolkit contains methods for Pushing and pulling various BHoM Objects to Oasys GSA. The toolkit is built and tested for GSA 8.7.0.45.

## How to use
The following is an example of a simple Push workflow in Grasshopper. It will look the same in Dynamo and logically the same in Excel.

<img src="https://user-images.githubusercontent.com/6352844/66757356-e91b6280-ee93-11e9-85a1-742c3f7e4fe7.png" width=600>

Please **be aware of the following note** though:

### Important note

Unlike other adapters, GSA software has an issue that does not allow us to start up the application from the Adapter itself.

Therefore, you will need to:

1. Start up GSA
1. In GSA, create a new project or open up an existing one
1. In Grasshopper/Dynamo/Excel, toggle the Adapter boolean on, so the Adapter gets attached to the process
1. Perform the Push (toggle the Push boolean on)

You can find additional information on BHoM and how to do your own scripts at the links below.

## Additional info on GSA_Toolkit
- [GSA specific features](https://github.com/BHoM/GSA_Toolkit/wiki/GSA-specific-adapter-features)
- [Comparison tables of the BHoM and GSA types](https://github.com/BHoM/GSA_Toolkit/wiki/BHoM---GSA-object-relations)
- [Known issues](https://github.com/BHoM/GSA_Toolkit/wiki/Known-issues)

## General guidance

- [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM#key-concept)
- [Structural Conventions](https://github.com/BHoM/documentation/wiki/BHoM-Structural-Conventions).
- [BHoM Adapter - General](https://github.com/BHoM/documentation/wiki/The-Adapter-Interface).
- [Structural Adapters](https://github.com/BHoM/documentation/wiki/Structural-Adapters).