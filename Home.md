**RDS_CheckAll** is modified BI script which checks for various issue that are found in p3d files. While original file is pretty nice diagnostic tool & I decided to add some autofixing bits so encoding of addons is even faster. 

**Current version of scripts checks for:**

* if res lod has more than 2 uv sets (3 are supported for visible lods)
* if special lod has more than single uv set (special lods don't require uv sets at all)
* if sections count is not too high
* if smooth edges or non triangulated faces are in shadow lod
* if geometry lods is closed, convex & has components
* isolated points 
* roadway lod 
* named properities
* file references
* duplicated selections (with difference only in casing)
* vertex & face flags
* empty resolution lods 