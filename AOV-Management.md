### About

AOV Management is where users can customise a rebuild by overriding automated settings 'Render Engine' and 'Lightgroup Regex' by assigning AOVs to the relevant columns / lists for their rebuild.

<br><img width="1696" height="418" alt="aov_management_main" src="https://github.com/user-attachments/assets/12425b00-20f1-4f35-9f2e-9a0d2d5c96d5" /><br>

AOVs must be added 1 per line in all columns. Adding multple AOVs to the same line (even with spaces) will break the rebuild.

<br><img width="562" height="439" alt="aov_management_lines" src="https://github.com/user-attachments/assets/4c6ef5eb-a9ef-4456-a450-41b3b8e33539" /><br>

When transferring AOVs between columns they should be **cut / paste**

<br><img width="1696" height="418" alt="aov_management_duplicates_01" src="https://github.com/user-attachments/assets/1b7cd20a-ca7e-403a-815c-fee52c1eb4bf" /><br>

**copy / paste** will leave duplicate AOVs in multiple columns and will trigger a warning message to the user use the AOV in only one column.

<br><img width="500" height="142" alt="aov_management_duplicates_02" src="https://github.com/user-attachments/assets/3cfe5d7e-be61-4beb-baeb-4f7e0af3b11f" /><br>

This rule does have one exception for the additive rebuild, whereby users can add duplicate AOvs to multiple (light and material) columns, and is intended for use to workaround a limitation that can occur working with a render that has an empty emission AOV or incomplete materials rebuild due to missing emission, and whereby the emission AOV maybe stored in a custom lightgroup AOV so can be used in both material and lightgroup breakouts. An example of such a render is can be found in the 'Limitations' page.

<br><img width="1696" height="418" alt="aov_management_duplicates_emission_01" src="https://github.com/user-attachments/assets/25def584-0f12-4897-b0bb-8db8543b8437" /><br>

<br><img width="500" height="184" alt="aov_management_duplicates_emission_02" src="https://github.com/user-attachments/assets/d4fab366-d8d7-45e4-8d0e-d3f720dedbdc" /><br>

### AOVs Read

This column lists LIGHT, MATERIAL & UTILITY AOVs found in the render.

It's read only (greyed out) by default for users to see assigned AOVs that match the corresponding list, and to prompt users to use the automated 'Render Engine' setting before editing. 

<br><img width="280" height="473" alt="aov_management_aov_read_01" src="https://github.com/user-attachments/assets/251cfe00-56fe-4490-abbd-b6c535370bad" /><br>


It is editable by checking on the 'Edit AOVs Read' button below.

If you cannot see AOVs you wish to populate in AOVs Read you can either update the Render Engine, cut / paste from UNASSIGNED READ: or update... 'Lightgroup Regex' to re-populate this column.

### AOVs Unassigned Read

Lists UNASSIGNED AOVs found in the render.

AOVs listed under UNASSIGNED READ:

can be cut to columns ADD LIGHTING: ADD MATERIALS: ADD UTILITIES: OMIT: (as per user preference for breakout or omission).

<br><img width="281" height="433" alt="aov_management_aov_unassigned_read" src="https://github.com/user-attachments/assets/95120144-bab4-48e1-8aa0-251f69fcf746" /><br>

### Add Lighting

Add custom or unassigned light AOVs found in the render to the 'Lightgroup' breakout by adding them to this list.

Custom or unassigned lights are typically listed under UNASSIGNED READ: in the previous (aov_unassigned_read) column.

<br><img width="283" height="433" alt="aov_management_add_light" src="https://github.com/user-attachments/assets/2d2fd925-0e26-4ac4-a70f-b76202c20c9b" /><br>

### Add Materials

Add custom materials found in the render to the 'Materials' breakout by adding to this list.

<br><img width="278" height="433" alt="aov_management_add_mats" src="https://github.com/user-attachments/assets/01a0e470-5377-4a78-bed5-07d14215875b" /><br>

### Add Utilities

Add custom utilities found in the render to the 'Utilities' breakout by adding to this list.

<br><img width="279" height="433" alt="aov_management_add_utils" src="https://github.com/user-attachments/assets/fb75cef5-4e45-481e-a118-0fdd7df07064" /><br>

### Omit List

Is where users can add AOVs from previous columns they wish to omit from the breakout.

Cryptomatte layers are added to the OMIT list by default.

<br><img width="283" height="433" alt="aov_management_omit" src="https://github.com/user-attachments/assets/8d167b65-4a03-44d9-8c67-ed2738fc93bd" /><br>

### Edit AOVs Read

Off by default. This can be checked on to edit AOVs Read column above.

<br><img width="280" height="473" alt="aov_management_edit_aov_read_01" src="https://github.com/user-attachments/assets/c773d756-00f9-4b5e-870b-b062d3184c53" /><br>

