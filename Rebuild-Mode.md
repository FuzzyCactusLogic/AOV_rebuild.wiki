### About

<br>**There are 2 rebuild modes:**<br>

<br>**Additive:** Starts with an empty image and plusses every AOV shuffled out together to rebuild the beauty.<br>

<br><img width="462" height="108" alt="rebuild_mode_add" src="https://github.com/user-attachments/assets/64507745-5d2a-4208-8545-5cfc35ef59be" /><br>

<br><img width="2496" height="500" alt="rebuild_mode_add_start" src="https://github.com/user-attachments/assets/231805fb-9ab8-403e-9321-ebf7f0d0de9f" /><br>

<br><img width="856" height="1321" alt="rebuild_mode_add_DAG" src="https://github.com/user-attachments/assets/10950c39-e054-4fdb-a0d9-afe622d7cb46" /><br>

<br>**Subtractive:** Starts with the beauty and takes each AOV from the complete image plussing it back one by one for all AOVs to restore the beauty (with modifications where needed).<br>

<br><img width="462" height="108" alt="rebuild_mode_sub" src="https://github.com/user-attachments/assets/e150a65f-6e01-48f1-bdba-45c6f7eb0dfa" /><br>

<br><img width="856" height="1321" alt="rebuild_mode_sub_DAG" src="https://github.com/user-attachments/assets/48247e54-caa3-470d-8a8b-899370e5b9df" /><br>

<br>These distinctions can be important depending on the render you are working with. If your render has unassigned materials or lights, or has denoise filters applied to only specific AOVs (only the beauty for example). If you rebuild with the additive method, comparing against the beauty these differences will be visible.<br>

<br><img width="2496" height="500" alt="rebuild_mode_add_denoise_eg_01" src="https://github.com/user-attachments/assets/7759c153-3204-4bcb-ac6b-ff4060be934e" /><br>

### divide / multiply loops

<br><img width="1060" height="971" alt="add_div_mult_eg_01" src="https://github.com/user-attachments/assets/9d36bb8d-3f9c-4f0d-a0c8-a7b7d4ed5090" /><br>

<br>It also matters when using divide / multiply loops. Material and lightgroup blocks need to rebuild back to the beauty before being merged to the larger rebuild through a divide / multiply loop. This is because the loop shows the difference between the rebuild and the beauty it's compared against. When testing the tool I found this can be problematic for emissive materials as they can also be considered lights in a 3D scene / render engine. This is a wider topic that highlights a limitation of the tool and requires a wiki page of it's own. Navigate to the 'Limitations' page to see this topic discussed in detail.<br>

## Summary

To summarise the rebuild mode options, 

* I recommend the additive method for QCing your lighters work to check for unassigned materials, lights, or denoise filters applied to only specific AOVs.

* I recommend  the subtractive method if you need to workaround such issues.