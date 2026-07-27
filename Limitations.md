As highlighted in other pages there is a limitation to using divide / multiply loops when rebuilding with materials and lightgroups simultaneously. As separate rebuild blocks they must rebuild back to the beauty before merging to the larger rebuild through a divide / multiply loop, this is because the loop shows the difference between the rebuild and the beauty it's compared against.

<br><img width="462" height="108" alt="rebuild_mode_add" src="https://github.com/user-attachments/assets/42764337-b9da-4bdd-aa9c-9faaaf563ee7" /><br>

In testing AOV_rebuild this became apparent to me for objects / materials that could be considered emissive. Only occurring in the additive rebuild as the subtractive method takes from, and then adds back to the beauty for each AOV, (so taking away then plussing back an empty emission AOV from the beauty does nothing). The emissive objects / materials are still in the (beauty) rebuild B pipe and can be taken from / plussed back if a lightgroup AOV has been assigned to these objects / materials. 

Compared to the additive rebuild where the composite starts from an empty image and each AOV must be plussed back to rebuild the beauty, an empty emission AOV means a missing emission AOV in the materials rebuild breaking the larger rebuild as it's passed through a divide / multiply loop. In the same regard (additive rebuild) if an emissive object / material is rendered through a lightgroup AOV and not an emission AOV, and if there are no other lightgroup AOVs to rebuild the lightgroups block back to beauty before it's passed through a divide / multiply loop, this will break the larger materials & lightgroups rebuild.

<br><img width="704" height="433" alt="add_div_mult_eg_02" src="https://github.com/user-attachments/assets/ed87422f-b835-43e2-9b60-3a33e40cc8b3" /><br>

As highlighted in the SideFX doc's this is a topic that is often a point of confusion for those who encounter it...

https://www.sidefx.com/docs/houdini/solaris/support/lpe.html

<br><img width="1011" height="" alt="hou_docs_CL_CO_lpe" src="https://github.com/user-attachments/assets/b484b2f5-2427-4993-ab1d-85c58a8a1dfa" /><br>

To show how the difference between emissive objects and light sources can be problematic for AOV_rebuild's additive rebuild divide / multiply loop I made some test renders (download link below) using Refining_Karma_Renders.hip (course link also below)

https://drive.google.com/file/d/1A-2HKG26n58i4QR5D4tbUSo56mWhFsCM/view?usp=sharing

https://www.sidefx.com/tutorials/refining-karma-renders/

Included in the test nuke script 'AOV_rebuild_karma_examples_v002.nk' are some rebuilds to show how the additive rebuild can break out of the box without the correct settings; and also how this can be fixed with one setting (at least for this Karma example). 

Lets take a tour of the issue here to understand it in full.

### Emissive Objects, Light Sources vs Additive Rebuild Divide / Multiply Loops

**Example 01: Broken Rebuild**

<br><img width="1700" height="" alt="panel_karma_vis_lights_01" src="https://github.com/user-attachments/assets/3cbf4090-7067-43f8-9b77-12790dcb1d76" /><br>

Take note how Lightgroup Regex assigns visiblelights AOV to the lightgroups rebuild.

<br><img width="2519" height="" alt="limitations_hou_22" src="https://github.com/user-attachments/assets/1fb5d901-acb8-4823-81a0-564c81a78819" /><br>

That's not very convenient! Let's think back to the SideFX doc's explanation of LPE's and how emissive objects / light sources render, then look at the problemaic AOV's from the render settings node in Houdini.

<br><img width="2559" height="" alt="hou_visible_lights" src="https://github.com/user-attachments/assets/0a702899-2ffc-4c5c-bb31-93dde3881a65" /><br>

The fix for additive rebuild in this example?

**Example 02: Correct Rebuild**

<br><img width="1700" height="640" alt="panel_karma_vis_lights_02" src="https://github.com/user-attachments/assets/573e07ad-fa36-438d-8c20-05bd4e5f8c0f" /><br>

<br><img width="2287" height="" alt="rebuild_mats_visiblelights_correct" src="https://github.com/user-attachments/assets/23aec606-f1f0-407a-a898-3fe7c15028cc" /><br>

Because of this I've added a feature to the additive rebuild whereby users can add duplicate AOVs to multiple (material & lightgroup) breakouts. It's not technically correct or relevant to this example but I thought it's a useful option and it comes with a warning to make users aware that duplicate AOVs in material and lightgroups breakouts can break the rebuild. 

<br><img width="500" height="185" alt="warning_emissive_01" src="https://github.com/user-attachments/assets/bbbfe224-1ba4-4c53-9702-f13412b5f932" /><br>

Thanks to Todd Manus [www.itodd.net](http://www.itodd.net/) for drawing this issue to my attention.

### Summary

When using divide / multiply loops for additive rebuilds, each material and lightgroups block must rebuild back to the beauty before being merged through a divide / multiply loop. 

Specific to the difference between emissive objects and light sources, for users unsure of the LPE events in their AOVs workarounds are..

* checking if the unassigned pipe is safe to use.
* using the subtractive rebuild.

As such this is documented as a limitation rather than 'known issue' to be fixed.

<br>
<br>

Had enough?

<br><img width="1920" height="" alt="red_pill_blue_pill" src="https://github.com/user-attachments/assets/b8d12ba8-bb40-406f-961a-cfe95b635311" /><br>

### Houdini 21.0.440 LPE Events Error

Jokes aside, there is one other observation worth sharing for those using Houdini 21.0.440. Although LPE events described in the SideFX doc's explain why emission and visiblelights AOVs render as they do, checking my test renders from Refining_Karma_Renders.hip I found emission AOVs rendered as both emissive objects and light sources, while visiblelights rendered empty.

<br><img width="2519" height="" alt="limitations_hou_21" src="https://github.com/user-attachments/assets/3be4c9b4-2293-455b-bb48-e128332dcd7e" /><br>

It's fixed in Houdini 22.0.368 and possibly in later versions of Houdini 21 but as I haven't tested in other Houdini 21 versions I can't comment. So just something to be aware of.
