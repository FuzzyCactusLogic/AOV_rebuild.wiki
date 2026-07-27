### 1. AOV_rebuild.py

Is based on Daniel Miller's course 'Dynamic Node Graphs with Python in Nuke' which rebuilds materials and lightgroups using a production approved method so users can grade both properties of their render in a safe manner which can be easy to break otherwise by adding and subtracting AOVs down the pipe. It also comes with an 'unassigned pipe' for QCing your lighters work by displaying unassigned AOVs.

**v1.1 Features:**

Support for the default naming conventions from render engines Arnold, Karma, RenderMan, V-Ray and a Generic option that uses regex for common use case AOV names.

Additive or Subtractive rebuild modes.

Regex to automate AOV management with user overrides taking priority when manual changes are needed.

Rebuild material and lightgroup AOVs together using divide / multiply loops (Please see Limitations page for full description).

Layout options and simplified UI.

QC option to check unassigned pipe for negative values (negative values will break the rebuild).

### 2. karma_albedo_raw_rebuild.nk 

Is a template to demonstrate AOV rebuilding with albedo AOVs in Nuke. It won't work for every use case so you will need to rebuild depending on the albedo AOVs you have in your render. To work as a complete rebuild you will first need to use AOV_rebuild.py to breakout all AOVs, then delete out materials that you intend to rebuild with albedo and stitch both templates together manually.

Please Note: this rebuild is producing unexpected results using renders from Houdini 22.0.368 so it's not advisable to use with Karma renders from 22.0.368).

### 3. vray_raw_rebuild.nk

Is a template to demonstrate AOV rebuilding with raw and filter AOVs in Nuke (as described in the Chaos Group V-Ray Docs, please see References). Again, to work as a complete rebuild you will first need to use AOV_rebuild.py to breakout all AOVs, then delete out materials that you intend to rebuild with raw / filter and stitch both templates together manually.

### 4. AOV_rebuild_karma_examples_v002.nk 

Was made for an earlier iteration of the project specific to Karma render engine and has been included as a dictionary / sandbox for users to test renders and rebuild AOVs from Karma. It includes EXRs rendered using Peter Arcara's Refining_Karma_Renders.hip from the tutorial series of the same name. These files are too large to upload to GitHub, so I've left a link below for those that want to use them..

https://drive.google.com/file/d/1xFd_NTzeSA4k5ENejdn-RPZtkI2HSJTL/view?usp=sharing

AOV_rebuild_karma_examples_v002.nk includes 

* A key of all default and extra render vars available in Karma H22, and some (but not all) of the custom render vars shown in Refining_Karma_Renders
* Emissive Objects, Light Sources vs Additive Rebuild Divide / Multiply Loops: Examples (examples to show limitations of AOV_rebuild and how to fix them)
* An albedo rebuild demonstrating the AOV_rebuild & karma_albedo_raw_rebuild.nk stitch.

AOV_rebuild_karma_examples_v002.nk uses Stamps for instancing and layout purposes so if you're not familiar with Stamps the link is at the bottom of the list of references so you can install it for Nuke.
