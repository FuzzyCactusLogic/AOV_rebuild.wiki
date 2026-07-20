Welcome to the AOV_rebuild wiki!

AOV_rebuild is project to automate multipass EXR decomposition and rebuild in Nuke, it includes a python script (AOV_rebuild.py) that can be installed to perform an additive or subtractive AOV rebuild in Nuke when a multipass EXR read node is appended upstream.

AOV_rebuild.py currently includes presets for render engines Arnold, Karma, RenderMan and V-Ray. 

AOV_rebuild.py is written with LLM assistance.

Also included are shelf tools (karma_albedo_raw_rebuild.nk), a Karma specific albedo rebuild template / example and (vray_raw_rebuild.nk) a V-Ray specific raw & filter rebuild template / example that are installed to the Channel menu in Nuke if the supplied .nuke package is used.