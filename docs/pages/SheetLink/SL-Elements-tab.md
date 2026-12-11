---
layout: default
title: Elements
parent: SheetLink
nav_order: 4
nav_sections:
  - title: "Instance, Type and Read-only"
    anchor: instance-type-and-read-only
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

# Elements

The first step is to select the SheetLink in the DiRootsOne menu and to choose the Elements tab. 

Steps:

1. Click a radio button to choose which categories to show:
   - **Whole Model** shows all existing model categories.
   - **Active View** shows the categories in the current view.
   - **Current Selection** shows the categories in the current selection. If elements are already selected in Revit when you open the tab, this option is chosen for you.

2. Use the checkboxes above the table to select to Include Linked Files and to Export by Type ID. Export by Type ID exports only the type parameters, with one row per type, so the instance parameters are not available. With Whole Model, it also lists the types that are not placed in the model.

   ![SheetLink including linked files and exporting by type ID](../../../assets\images\SheetLink\SH-El-LinkedfileTypeID.png)<br />
   <sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

3. Select a category in the Select Category table, and use the checkboxes in the table below to choose the specifics type elements. Select Hide un-checked categories or Hide un-checked elements below a table to show only its checked rows.

   Right-click the elements in the table to choose Select Highlighted Elements or Show Highlighted Elements. The menu also offers Isolate Highlighted Elements, or Unisolate Highlighted Elements when a temporary isolate is active in the view.

![SheetLink choosing elements](../../../assets\images\SheetLink\SH-El-SelectElements.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Search Categories

The search box will search for categories contained in the Select Categories and the Select Elements column.  

![SheetLink Searching for model categories and elements](../../../assets\images\SheetLink\SH-El-SearchElements.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

## Instance, Type and Read-only

Once you've chosen the elements, SheetLink has options to see only instance, type and read-only parameters.

Click on the table headers to select the instance parameters, for example.

Right-click the Available Parameters or Selected Parameters list to choose Order By Instance, Order By Type or Select All.

{: .note }
If selected, the instance parameters, will shown it in the green.
If selected the type parameters, will be shown it in the yellow.
If selected the read-only parameters, will be shown in the red.

![SheetLink select the parameters](../../../assets\images\SheetLink\SH-El-Instance.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Search Available Parameters

The search box will search for parameters contained in the Available Parameters column.  

![SheetLink Searching for available parameters](../../../assets\images\SheetLink\SH-El-SearchParameters.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

## Selected Parameters

Parameter selection:
1. Select the parameters in the Available Parameters table.
2. Click on the arrows to add or remove from the Selected Parameters table.


![SheetLink adding and removing parameters](../../../assets\images\SheetLink\SH-El-AddRemove.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Search Selected Parameters

The search box will search for parameters contained in the Selected Parameters column.  

![SheetLink Searching for selected parameters](../../../assets\images\SheetLink\SH-El-SearchSelectedPar.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Order the Selected Parameters

Use the arrows above the Selected Parameters table, to sort the parameters to be exported.  

![SheetLink order the selected parameters](../../../assets\images\SheetLink\SH-El-OrderParam.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Filter elements within a section box

You have the ability to use existing 3D view or duplicate it. Visualize only filtered elements or all elements within Section Box, with the possibility of defining the displacement of the marked elements.

![SheetLink filter elements within a section box](../../../assets\images\SheetLink\SH-El-Bx.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Isolate Selection

The Isolate Selection button allows you filter the selected categories in a Temporary View (Hide/Isolate).

![SheetLink isolate categories selected](../../../assets\images\SheetLink\SH-El-Isolate.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Export Project Standards

The Export Project Standards button allows you to export the main project data to Excel or Google Drive. The data to be exported is the Project Information, Object Styles, Line Styles and Families.

![SheetLink Export Project Standard to Excel or Google Drive](../../../assets\images\SheetLink\SH-El-ExportProject.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Import Project Standards file

You can also edit some Project Information and to import to update the current model.

![SheetLink Import Project Standards file](../../../assets\images\SheetLink\SH-El-ImportProject.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Reset Values

Select the Reset Values button to clear all the elements and available and selected parameters.

![SheetLink Reset Values](../../../assets\images\SheetLink\SH-El-ResetValues.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

### Preview/Edit

Click to preview and edit the sheet before exporting it. Reset Values in the Preview tab discards your edits and reloads the sheet. Click Update Model in the Preview tab to write the edited values directly to the Revit model, without exporting to Excel first.

In the preview, select two or more cells and drag the fill handle to continue their number pattern. For example, type 1 and 3 in two cells, one below the other, select both and drag down to get 5, 7, 9.

![SheetLink Reset Values](../../../assets\images\SheetLink\SH-El-Preview.gif)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Export

Click to export the sheet to Google Drive or Excel. The Export Options dialog opens first. Open Excel File After Export is selected by default and opens the Excel file when the export is finished.

![SheetLink Export sheet](../../../assets\images\SheetLink\SH-El-Export.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

The Excel file is editable and after the editing of it you can be imported through SheetLink.
{: .note }
Open the Instruction tab in your Excel file to view the color legend.

{: .note }
Yellow: Type Value
Red: Read-only Value. This fields can not be edited.
Grey: Parameter does not exist for this element.

{: .note }
If you are altering the value of 'Type Parameters', ensure that you have the same value for all elements with the same 'Type ID'

### Import

If you have made any edits to the file, import it and update the current model in Revit. Before importing the file, you can preview the sheet to be sure, and then complete the import. To preview, choose Preview Import in the Import dropdown and select the file. The file opens in the Preview tab, where you can edit it and click Update Model to import it.

![SheetLink Import file](../../../assets\images\SheetLink\SH-El-Import.png)  
<sub>Note: the version on the image may not reflect the [latest version of SheetLink/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

{: .note }
- Import file from Google Drive or from Excel.
- Track the file import progress bar.

---

Let's go to the next tab to manage the Schedules.
