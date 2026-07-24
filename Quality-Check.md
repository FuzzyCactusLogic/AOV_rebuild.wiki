### About

<br><img width="838" height="100" alt="qc" src="https://github.com/user-attachments/assets/9fdbb142-c096-4335-93c8-76644bb4e122" /><br>

The QC options were built as I tested the unassigned pipe which (judging from the renders I tested it with) more often than not contained negative values meaning the unassigned pipe was not suitable to add to the rebuild.

(For further reading on the unassigned pipe and how it should be considered as part of the toolset, please see the 'Unassigned Pipe' page.)

### Check for negative values (Materials Unassigned Pipe)

<br><img width="838" height="100" alt="qc_mats" src="https://github.com/user-attachments/assets/28998653-d948-4cbf-9437-6226ea366f39" /><br>

As the title describes, checking this option on will trigger a curve tool to run a min and max pixel value check for the selected node for the full frame range set in your script's project settings. (The larger format, longer frame range, more AOVs and higher bitrate your render is will cause this operation to slow so worth considering before you run as this check can be done manually after a rebuild is made).

<br><img width="1271" height="400" alt="qc_mats_pos" src="https://github.com/user-attachments/assets/770072a7-c39e-4295-a2f2-58d38654966f" /><br>

### Check for negative values (Lights Unassigned Pipe)

<br><img width="838" height="100" alt="qc_lights" src="https://github.com/user-attachments/assets/82df6a6f-af52-4236-bfe5-b0dd11d73847" /><br>

The same operation as Check for negative values (Materials Unassigned Pipe) but for the lightgroups rebuild.

<br><img width="1271" height="400" alt="qc_lights_neg" src="https://github.com/user-attachments/assets/0b68e438-a3eb-4a08-9dcb-3bf95eb246a1" /><br>