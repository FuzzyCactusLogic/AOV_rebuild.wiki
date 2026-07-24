### Welcome to the AOV_rebuild wiki!

<br><img width="1699" height="608" alt="panel_default" src="https://github.com/user-attachments/assets/1f495846-5edd-48cc-9172-47ac6e31afb0" />



<br>AOV_rebuild is project to automate multipass EXR decomposition and recomposition in Nuke, it includes a python script (AOV_rebuild.py) that can be installed to perform an additive or subtractive AOV rebuild in Nuke when a multipass EXR read node is appended upstream.

This tool currently includes naming convention presets for render engines Arnold, Karma, RenderMan and V-Ray. 

AOV_rebuild.py code is LLM assisted.

Also included are shelf tools (karma_albedo_raw_rebuild.nk), a Karma specific albedo rebuild template / example and (vray_raw_rebuild.nk) a V-Ray specific raw & filter rebuild template / example that are installed to the Channel menu in Nuke if the supplied .nuke package is used.
