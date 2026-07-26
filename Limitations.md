As highlighted in other pages there is a limitation to using divide / multiply loops when rebuilding with materials and lightgroups simultaneously. As separate rebuild blocks they must rebuild back to the beauty before merging to the larger rebuild through a divide / multiply loop, this is because the loop shows the difference between the rebuild and the beauty it's compared against.

<br><img width="462" height="108" alt="rebuild_mode_add" src="https://github.com/user-attachments/assets/42764337-b9da-4bdd-aa9c-9faaaf563ee7" /><br>

In testing this become apparent to me for emissive objects / materials. Only occurring in the additive rebuild as the subtractive method takes from, and then adds back to the beauty for each AOV, (so taking away then plussing back an empty emission AOV from the beauty does nothing). The emissive objects / materials are still in the (beauty) rebuild B pipe and can be taken from / plussed back if a lightgroup AOV has been assigned to these objects / materials. 

Compared to the additive rebuild where the composite starts from an empty image and each AOV must be plussed back to rebuild the beauty, an empty emission AOV means a missing emission AOV in the materials rebuild breaking the larger rebuild as it's passed through a divide / multiply loop. In the same regard (additive rebuild) if an emissive object / material is rendered through a lightgroup AOV and not an emission AOV, and if there are no other lightgroup AOVs to rebuild the lightgroups block back to beauty before it's passed through a divide / multiply loop, this will break the larger materials & lightgroups rebuild.

<br><img width="704" height="433" alt="add_div_mult_eg_02" src="https://github.com/user-attachments/assets/ed87422f-b835-43e2-9b60-3a33e40cc8b3" /><br>

Using Peter Arcara's Refining_Karma_Renders.hip

https://www.sidefx.com/tutorials/refining-karma-renders/

I'm tracking the progress Karma and I've included a test nuke script 'AOV_rebuild_karma_examples_v002.nk'

and test renders from Houdini 21.0.440 & Houdini 22.0.368.

https://drive.google.com/file/d/1oVDAC-iFaeBTs-isUS_eOqc0xtpHIKxb/view?usp=sharing

For an overview of 'AOV_rebuild_karma_examples_v002.nk' and how to use the render files using the link above please see the 'AOV_rebuild_karma_examples_v002.nk' wiki page.

To get back to the topic of Limitations Out of the box I observed that H21 renders emissive AOvs when selected but not 'visible_lights', whereas H22 does the opposite. (download link below, also available from the 'Contents' page)

It's easily worked around with manual adjustments and I've added a feature to the additive rebuild whereby users can add duplicate AOVs to multiple (material & lightgroup) breakouts, so I've documented it as a limitation rather than 'known issue' to be fixed.

Thanks to Todd Manus [www.itodd.net](http://www.itodd.net/) for first drawing this issue to my attention.

### Summary

When using divide / multiply loops for additive rebuilds, each material and lightgroups block must rebuild back to the beauty before being merged through a divide / multiply loop.