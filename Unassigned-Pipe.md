### About

The unassigned pipe allows the user to check that the lighter assigned all lights and materials in the 3D scene the image was rendered from.

As discussed in the 'Quality Check' page, once all assigned AOVs from a materials or lightgroups breakout are taken from the beauty if any lights and / or materials were not assigned, or denoise filters were applied to only specific AOVs at render time in 3D, the resulting image could likely contain negative values and therefore be unsuitable to add the rebuild. In such circumstances the best practice is to re-open the 3D scene and make the amendments needed so the unassigned pipe is found empty when a new rebuild is made in compositing.

<br><img width="2256" height="" alt="unassigned_denoise" src="https://github.com/user-attachments/assets/f7cf21af-c0d7-4595-bc82-02afdd515b0d" /><br>

That said, real world constraints might not allow for such amendments and the unassigned pipe may still be used if it's checked correctly. The quality check tools will give you the pixel values for your image and if there are no negative values this is a good start point. Otherwise clamping to 0 and / or color correcting to approximate a match to the beauty might suffice but adding the unassigned pipe to a rebuild should always be checked carefully beforehand.

<br><img width="2256" height="525" alt="unassigned_sub" src="https://github.com/user-attachments/assets/513524db-f80b-4dae-9558-6e1be8aeb82a" /><br>