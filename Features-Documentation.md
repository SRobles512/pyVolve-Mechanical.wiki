# Features Documentation Page

## Detach Rod From Structure


### Description
When placing MEP Fabrication Hangers, Revit attaches the rod to the structure automatically, preventing the user from adjusting the rod length for the hanger. This tool allows the user to adjust the rod length. It works on single rod and trapeze hangers. However, as of now, you can only modify one hanger at a time.

### How To:
1. Select the hanger.
2. Click on the tool button.
3. Input the desired distance below the structure into the text box, following one of the six formats listed. (INSERT PNG FILE HERE)
4. Click Enter.

### Future Developments:
- Modify the script to allow the modification of multiple hangers in one transaction.

---

## Insulation Automation

### Description
When modeling piping systems, verifying that the correct insulation specification is selected for different sections of pipe can become tedious. This tool allows the user to input their desired insulation specification schedule and automate the placement of correctly sized insulation.

### How To:
**Step 1:** List Insulation Types  
If this is your first time using this tool, you will need to use the List Insulation Types tool first. This will provide a list of all Insulation Types available in the current project. The numbers next to the Insulation Types will be needed for the next step. (INSERT PNG FILE HERE)

**Step 2:** Set Insulation Specification  
Next, use the Set Insulation Specification tool to change the insulation specifications to match your desired specification. A pop-up window will appear with four columns:
- The first column is where you name your specification.
- The second and third columns are where the minimum OD and maximum OD are specified for that service. Enter the size in decimal form (e.g., 2.5 for 2 1/2").
- The fourth column is where the Insulation Type number is input.

**Step 3:** Place Insulation  
Finally, use the Place Insulation tool:
1. Select all the elements you wish to insulate.
2. Click on the "Place Insulation" button.
3. Choose the service from the drop-down menu and click Enter. Insulation will be applied.

**Note:** Due to Revit API limitations, insulation cannot be applied to pipes with connected taps (e.g., Thread-O-Lets).

---

## Tools in Development

### Alignment Tools
- Align by Bottom of Insulation
- Align by Bottom of Pipe
- Align by Top of Insulation
- Align by Top of Pipe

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

### Additional Tools
- Reconnect Element Tool

