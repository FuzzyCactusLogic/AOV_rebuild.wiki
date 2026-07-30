### About

This updated nuke script brings everything (Karma) in the project into one place to show examples of AOV_rebuild and track development of Karma render engine.

### Render Files

To use the render files

https://drive.google.com/file/d/1xFd_NTzeSA4k5ENejdn-RPZtkI2HSJTL/view?usp=sharing

Download render.zip and extract inside AOV_rebuild_karma_examples folder (where you've placed it on disk).

(eg.) _/example/directory/path/AOV_rebuild_karma_examples/renders_

Be sure to keep this script 'AOV_rebuild_karma_examples_v002.nk' in the AOV_rebuild_karma_examples folder for relative file paths to match.

<br><img width="594" height="162" alt="render_files_01" src="https://github.com/user-attachments/assets/e346c20f-a56d-42a8-b1d6-a63d7152d5e0" /><br>

Once these are loaded correctly, you might need to update the colorspace knob of each read to match the version of ACES your version of Nuke is using.

<br><img width="1948" height="" alt="examples_v002_reads_01" src="https://github.com/user-attachments/assets/790629fb-6557-4fd1-b697-e25cb45c9cab" /><br>

### Stamps

This script uses Stamps for instancing and layout purposes so if you're not familiar with Stamps here's the link.

https://github.com/adrianpueyo/Stamps

### Master Switch

Then use the 'Master_Switch' to toggle the viewer between versions of Houdini 21.0.440 & Houdini 22.0.368 and CPU / XPU.

<br><img width="2516" height="" alt="examples_v002_switch_01" src="https://github.com/user-attachments/assets/861d8640-ab2f-4c52-b51c-cfa921e93a99" /><br>

### Layers Key

All layers from Houdini's Karma Render Settings node shuffled with postage stamps.

<br><img width="2550" height="" alt="examples_v002_layers_key" src="https://github.com/user-attachments/assets/08dd22f8-f09f-45ca-b44d-1e3d60bbab36" /><br>

### Emissive Objects, Light Sources vs Additive Rebuild Divide / Multiply Loops: Examples

As discussed in the 'Limitations' page; examples of Emissive Objects, Light Sources vs Additive Rebuild Divide / Multiply Loops.

### Albedo rebuild error in Houdini 22.0.368

Out of the box Houdini 22.0.368 renders are significantly improved which is great! The only thing I can't figure out between these versions is that renders from Houdini 22.0.368 do not divide color from light as expected in the albedo rebuild.

<br><img width="2517" height="" alt="examples_v002_albedo_error_01" src="https://github.com/user-attachments/assets/fa562d37-281c-4c21-8922-ca597e7683e4" /><br>

Without separating color from light to grade the albedo alone, the shelf tool 'karma_albedo_raw_rebuild.nk' included in the project doesn't work. If anyone using this project knows what is wrong I'd be very grateful if you would contact me with the answer via the issues page. 

All renders are created from the same scene file in Houdini with default settings.
