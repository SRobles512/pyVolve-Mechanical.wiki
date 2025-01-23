# Features Documentation Page

## Adjust Rod Length
![image](https://github.com/user-attachments/assets/c6d1869c-a980-495a-acc2-ec232b136063)


### Description
When placing MEP Fabrication Hangers, Revit attaches the rod to the structure automatically, preventing the user from adjusting the rod length for the hanger. This tool allows the user to adjust the rod length. It works on single rod and trapeze hangers. However, as of now, you can only modify one hanger at a time.

### How To:
1. Select the hanger you wish to modify.
2. Click on the tool button.
3. Input the desired distance below the structure into the text box, following one of the six formats listed.
4. Click Enter.


![image](https://github.com/user-attachments/assets/dc144577-c412-4ed6-a302-f1872cdbcb90)

![image](https://github.com/user-attachments/assets/75f36b3a-f646-4dee-9d15-ea4728fb86b6)

![image](https://github.com/user-attachments/assets/6138f7f2-12ce-46b4-bc18-267a64e07327)


### Future Developments:
- Modify the script to allow the modification of multiple hangers in one transaction.

---

## Insulation Automation

![image](https://github.com/user-attachments/assets/560ceb43-673a-4e0d-b2cb-43b8b5ccd2c6)

### Description
When modeling piping systems, verifying that the correct insulation specification is selected for different sections of pipe can become tedious. This tool allows the user to input their desired insulation specification schedule and automate the placement of correctly sized insulation.

### How To:
**The example below will be for a Chilled Water system with the following specifications:**
| Pipe OD | 1/2" | 1" | 1 1/2" | 2" |
| :---:   | :---: | :---: | :---: | :---: |
| Insulation Size| Fiberglass 1/2" | Fiberglass 1" | Fiberglass 1 1/2" | Fiberglass 2" |

**Step 1:** List Insulation Types  
If this is your first time using this tool, you will need to use the List Insulation Types tool first. This will provide a list of all Insulation Types available in the current project. The numbers next to the Insulation Types will be needed for the next step.

![image](https://github.com/user-attachments/assets/3f72c85f-45a5-40cc-a955-0e8d7f6ee563)


**Step 2:** Set Insulation Specification  
Next, use the Set Insulation Specification tool to change the insulation specifications to match your desired specification. A pop-up window will appear with four columns:
- The first column is where you name your specification.
- The second and third columns are where the minimum OD and maximum OD are specified for that service. Enter the size in decimal form (e.g., 2.5 for 2 1/2").
- The fourth column is where the Insulation Type number is input.

![image](https://github.com/user-attachments/assets/cc476bbd-3b1f-4742-ab50-60e7f7e34e47)

**Step 3:** Place Insulation  
Finally, use the Place Insulation tool:
1. Select all the elements you wish to insulate.
2. Click on the "Place Insulation" button.
3. Choose the service from the drop-down menu and click Enter. Insulation will be applied.

![image](https://github.com/user-attachments/assets/cfeb9711-317b-478f-8f19-9980116d11ce)
![image](https://github.com/user-attachments/assets/97f2bf91-edf6-43da-b665-4cd64694cc37)




**Note:** Due to Revit API limitations, insulation cannot be applied to pipes with connected taps (e.g., Thread-O-Lets).

## Elevation Alignment
![image](https://github.com/user-attachments/assets/c8d56d41-68b4-4ce7-aafd-bab7c9109545)


### Description
Allows the user to align multiple pipe elevations to one pipe. The user can choose from the following:
> _Align by BOI_ - Bottom of Insulation: Aligns the bottom of insulation of the selected pipes to the bottom of insulation the reference pipe. If a pipe does not have insulation it will align the bottom of the pipe.
![image](https://github.com/user-attachments/assets/c2d00701-0a2b-45c3-b929-1be226d5310f)


> _Align by BOP_ - Bottom of Pipe: Aligns the bottom of pipe of the selected pipes to the bottom of pipe the reference pipe. If a pipe has insulation it will still align the bottom of the pipe, not the bottom of insulation.
![image](https://github.com/user-attachments/assets/a04d0b69-6bf4-4ecb-89ec-7e311d8a6d7e)


> _Align by TOI_ - Top of Insulation: Aligns the top of insulation of the selected pipes to the top of insulation the reference pipe. If a pipe does not have insulation it will align the top of the pipe.
![image](https://github.com/user-attachments/assets/3783b220-0bcf-48bd-877c-d4650dd70a7b)


> _Align by TOP_ - Top of Pipe: Aligns the top of pipe of the selected pipes to the top of pipe the reference pipe. If a pipe has insulation it will still align the top of the pipe, not the top of insulation.
![image](https://github.com/user-attachments/assets/e791bb97-da29-47f7-b946-06f2c5d2eac3)


> _Align by Center_ - Centerline: Aligns the Centerline of the selected pipes to the Centerline of the reference pipe.
![image](https://github.com/user-attachments/assets/57fddb65-8b71-4860-816a-657b2a6d7bd5)


### How To:
1. Select the desired alignment method tool.

2. Select ONE reference pipe
![image](https://github.com/user-attachments/assets/7d5759b6-88e6-435f-af71-2f363763ebeb)

3. Select target pipes and when done click the finish button. 
![image](https://github.com/user-attachments/assets/cabfd952-52a1-4b5b-b728-dce7486e82da)
![image](https://github.com/user-attachments/assets/7e2b05f3-a773-4290-850b-923ebea27995)

4. A pop up window will tell you how many pipes were successfully aligned. 
![image](https://github.com/user-attachments/assets/1241e6e0-1bcd-41bc-8bfd-f476514a7e68)


---

## Tools in Development

### Offset Tools
- Place Offset on Same Plane
- Rolling Offset

### Rotation Tools
- Rotate by X-Axis
- Rotate by Y-Axis
- Rotate by Z-Axis
- Rotate by Connection

### Spacing Tools
- Spread Distance by Center-to-Center Measurement
- Spread Distance Between Pipes

### View Management Tools
- Toggle Grids
- Toggle Levels
- Show View Range

### QAQC Tools
- Check Pipe Connections
- Check Pipe Lengths
- Check Hanger hosts

### Additional Tools
- Reconnect Element Tool

