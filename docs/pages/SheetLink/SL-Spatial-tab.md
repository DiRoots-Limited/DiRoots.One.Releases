---
layout: default
title: Spatial
parent: SheetLink
nav_order: 6
nav_sections:
  - title: "Instance and Read-only"
    anchor: instance-and-read-only
  - title: "Selected Parameters"
    anchor: selected-parameters
---

# SheetLink
{: .no_toc }
Export your Revit model data (by categories, elements, schedules) to Excel and Google Sheets. Edit the data and import it back to update the model.
## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Spatial

The first step is to select the SheetLink from the DiRootsOne menu and to choose the Spatial tab.
Make sure you have rooms or spaces created in the model, to be exported by SheetLink from DiRootsOne. 

Steps:

1. Use the dropdown above the table to choose Rooms or Spaces, then use the checkboxes to select the rooms or spaces to get the parameters. Select Hide un-checked elements below the table to show only the checked rows. Click the Reload button next to the dropdown to reload the changes from the model.

   ![SheetLink selecting rooms or spaces](../../../assets\images\SheetLink\SH-Sp-SelectRooms.gif)<br />
   <sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

2. Use the checkboxes above the table to select the Include Linked Files option.

![SheetLink including linked files](../../../assets\images\SheetLink\SH-Sp-IncludeLinked.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Search Rooms or Spaces

The search box will search for Rooms or Spaces contained in the Select column.

![SheetLink Searching for Rooms or Spaces](../../../assets\images\SheetLink\SH-Sp-SearchRoom.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Highlighted Elements

Select some rooms or spaces and right-click to choose Select Highlighted Elements or Show Highlighted Elements.

{: .note }
Make sure you have the correct view opened to highlight the room.
If you do not have the correct view opened, the SheetLink can find the view, but could take a long time.

![SheetLink highlight Rooms or Spaces](../../../assets\images\SheetLink\SH-Sp-Higlight.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

## Instance and Read-only

After choosing the Rooms or Spaces, the SheetLink has options to see only the instance and read-only parameters.

Click on the table headers to select the instance parameters, for example.

{: .note }
Rooms and Spaces do not have type parameters, so only the instance and read-only options will appear. Instance parameters are shown in green; read-only parameters are shown in red.
  
![SheetLink select the parameters](../../../assets\images\SheetLink\SH-Sp-Instance.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Search Available Parameters

The search box will search for parameters contained in the Available Parameters column.  

![SheetLink Searching for available parameters](../../../assets\images\SheetLink\SH-Sp-SearchParam.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

## Selected Parameters

Parameter selection:
1. Select the parameters in the Available Parameters table.
2. Click on the arrows to add or remove from the Selected Parameters table.


![SheetLink adding and removing parameters](../../../assets\images\SheetLink\SH-Sp-AddRemove.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Search Selected Parameters

The search box will search for parameters contained in the Selected Parameters column.  

![SheetLink Searching for selected parameters](../../../assets\images\SheetLink\SH-Sp-SearchSelected.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Order the Selected Parameters

Use the arrows above the Selected Parameters table, to sort the parameters to be exported.  

![SheetLink order the selected parameters](../../../assets\images\SheetLink\SH-Sp-Order.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Reset Values

Select the Reset Values button to clear all the available parameters and selected parameters.

![SheetLink Reset Values](../../../assets\images\SheetLink\SH-Sp-Reset.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Preview/Edit

Click to preview and to edit the sheet before exporting it. Reset Values in the Preview tab discards your edits and reloads the sheet. Click Update Model in the Preview tab to write the edited values directly to the Revit model, without exporting to Excel first.

In the preview, select two or more cells and drag the fill handle to continue their number pattern. For example, type 1 and 3 in two cells, one below the other, select both and drag down to get 5, 7, 9.

![SheetLink Preview](../../../assets\images\SheetLink\SH-Sp-Preview.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Export

Click Export Template to export the sheet to Google Drive or Excel. The Export Options dialog opens first. Open Excel File After Export is selected by default and opens the Excel file when the export is finished.

![SheetLink Export sheet](../../../assets\images\SheetLink\SH-Sp-Export.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

The Excel file is editable and after the editing of it you can import through SheetLink. The Spatial SheetLink allows you to create more rooms on Excel file exported, or export an empty Excel file template, to create rooms.

{: .note }
Open the Instruction tab in your Excel file to view the color legend and other information.

{: .note }
Yellow: Type Value.
Red: Read-only Value. This fields can not be edited.
Grey: Parameter does not exist for this element.

{: .note }
To create new Rooms or Spaces you should add new rows of information. Provide a minimum of Number, Name, and Phase parameter values to create correctly Rooms and Spaces. Please don’t input values to the GUID(hidden) and Element ID columns for new rows. Revit will automatically assign GUID and Element ID when elements are created.

Follow the example below.
![SheetLink creating rooms](../../../assets\images\SheetLink\SH-Sp-CreateRooms.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Import

If you have made any edits to the file, import it and update the rooms and spaces in Revit. Before importing the file, you can preview the sheet to make sure, and then complete the import. To preview, choose Preview Import in the Import dropdown and select the file. The file opens in the Preview tab, where you can edit it and click Update Model to import it.

![SheetLink Import file](../../../assets\images\SheetLink\SH-Sc-Import.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

{: .note }
- Import file from Google Drive or from Excel.
- Track the file import progress bar.

Note if you have created rooms or spaces in the Excel file, these will be created on Revit and can now be assigned to the model.

![SheetLink assign created rooms](../../../assets\images\SheetLink\SH-Sp-CreateRoom.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

If you want to find out more about SheetLink and explore detailed tutorials on how to use it, visit our YouTube channel. There, you'll find a series of videos that can help answer questions and improve your knowledge. Be sure to check it out and subscribe to keep up to date with our news and tips!

[DiRoots Channel](https://www.youtube.com/@DiRootsNews){: .btn .btn-di-orange }
