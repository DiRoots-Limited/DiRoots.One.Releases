---
layout: default
title: PointKit
parent: PointKit
nav_exclude: true
nav_order: 1
nav_sections:
  - title: "Select Points"
    anchor: select-points
  - title: "Import DXF File"
    anchor: import-dxf-file
  - title: "Import ASCII point cloud file"
    anchor: import-ascii-point-cloud-file
  - title: "Export"
    anchor: export
  - title: "Point Cloud Manager"
    anchor: point-cloud-manager
---

<span id="pointkit"></span>

# PointKit
{: .no_toc }
Autodesk Revit Add-in to boost your productivity when working with Point Clouds.
## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Select Points

Click the arrow next to **Select Points** to choose **Select Points** or **Select Between Levels**.

### Select Points

Draw a box around the points you need, and PointKit isolates them.

Steps:

1. Open a plan view that shows the point cloud.
2. Click **Select Points**.
3. Click and drag a box around the points you want to keep.

![PointKit select points](../../../assets\images\PointKit\PK-SelectPoints.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Select Between Levels

Keep only the points between two levels.

Steps:

1. Open a view that shows the point cloud, for example a section. A 3D view must be orthographic, not perspective.
2. Click the arrow next to **Select Points** and choose **Select Between Levels**.
3. Under **Select start and end levels**, choose the start level and the end level. Use **Offsets** to move either limit up or down.
4. Click **Isolate**.

![PointKit select between levels](../../../assets\images\PointKit\PK-SelectLevel.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Undo, Redo and Reset

Step through your selections with the small buttons next to **Select Points**.

- **Undo** reverts the last selection.
- **Redo** reapplies the selection you just undid.
- **Reset** clears all selections, so no points are isolated.

![PointKit undo, redo and reset](../../../assets\images\PointKit\PK-UndoRedo.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### Show/Hide

Click **Show/Hide** to hide all point clouds in the current view. If any of them is already hidden, it shows the hidden ones instead.

![PointKit show/hide](../../../assets\images\PointKit\PK-ShowHide.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

## Import DXF File

Import a DXF file into a new family. PointKit creates the family from the template you choose, opens it and imports the file.

Steps:

1. Click **Import DXF File**.
2. Click **Browse** and select your family templates folder. Then choose a template under **Select Family Template**.
3. Choose how to place the file: **Import Center to Center** or **Import Origin to Internal Origin**.
4. Click **Import** and select the .dxf file.

![PointKit import dxf](../../../assets\images\PointKit\PK-ImportDXF.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

## Import ASCII point cloud file

Import a point cloud saved as an ASCII text file (.pts or .xyz).

Steps:

1. Click the arrow next to **Import DXF File** and choose **Import ASCII point cloud file**.
2. Select the .pts or .xyz file on your computer.

The file's origin is placed at Revit's internal origin.

On each line, separate the values with commas or with any number of spaces and tabs. Lines that cannot be read as a point, for example lines with fewer than three values or with a value that is not a number, are skipped. If the point cloud cannot be created, or the file has no readable point, the import is cancelled and nothing is added to the model.

![PointKit import ASCII point cloud file](../../../assets\images\PointKit\PK-ImportASCII.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

## Export

Export the isolated points, or the whole point cloud when nothing is isolated.

Steps:

1. Click **Export**.
2. Choose **Export Points**, **Export Mesh** or both.
3. Choose the density: **Low Density**, **Medium Density** or **High Density**.
4. **Open Family After Export (Only For DXF Files)** is selected by default. It creates a family from the exported .dxf file and opens it: browse to your family templates folder, then choose a family template and the orientation (**Import Center to Center** or **Import Origin to Internal Origin**). Clear the checkbox if you only need the file.
5. Click **Export** and choose where to save the file.

{: .note }
Points alone can be saved as .pts, .xyz or .dxf. When **Export Mesh** is selected, the file is saved as .dxf. DXF files are in meters, at the point cloud's position in the model. PointKit skips the mesh for a flat or nearly flat point cloud, so also select **Export Points** to keep the points.

![PointKit export](../../../assets\images\PointKit\PK-Export.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

---

## Point Cloud Manager

Filter the point clouds in your project by level range and boundary, so you can work on one floor or one area of a large scan at a time.

{: .note }
Point Cloud Manager works in project models only. Point clouds in linked models are not supported.

Steps:

1. Open a view that shows the point cloud.
2. On the **DiRootsOne** tab, click **Point Cloud Manager** to show the pane.
3. Optional: under **Levels**, click the space between two Building Story levels to limit the height.
4. At the top of the pane, click **New** and drag a rectangle around the area you want to work in.

![PointKit Point Cloud Manager draw a boundary around part of the point cloud](../../../assets/images/PointKit/PK-PointCloudManager-NewBoundary.gif)  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

The pane has two parts. **In View** holds what applies to the active view. **Whole Model** holds what applies to every view.

![PointKit Point Cloud Manager pane](../../../assets/images/PointKit/PK-PointCloudManager-Pane.png){: width="420" }  
<sub>Note: the version on the image may not reflect the [latest version of PointKit/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>

### In View

- **Clouds**
  - Click the eye to show or hide a point cloud in the active view.
  - Right-click a cloud for **Select**, **Isolate in View**, **Zoom to cloud**, **Show/Hide** and **Export visible points…**.
- **Display Settings**
  - **Color**: choose **No override** (the scan's own colors), **By levels** (one color per Building Story level, from blue at the bottom to red at the top), **By scan**, **Intensity** or **Normals**. If a view template controls the point cloud colors, change them in the template.
  - **Halftone**: fades the points.
  - **Point size**: some color modes lock it, and its tooltip says why.
- **Presets**: click **+** to save the cloud visibility and display settings. Click a preset to restore them.

### Whole Model

- **Levels**
  - Click the space between two Building Story levels, or drag over several spaces.
  - Shift+click another space to extend the range. Click a single selected space again to clear it.
  - Use **Top** and **Bottom** at the bottom of the pane to move a limit.
  - A grayed space between levels has no points inside the active boundary.
- **Boundaries**
  - Click **New** at the top of the pane and drag a rectangle in a plan, section, elevation or orthographic 3D view. While you draw, the active boundary is removed so you can see the points around it, and the level range is kept. A rectangle with no points in that range is saved grayed out.
  - Click a boundary to apply it, and click it again to clear it.
  - Right-click a boundary to **Rename**, **Duplicate** or **Delete** it.
  - Click **Redraw** to narrow a boundary you drew. To include points outside it, use **New**.
- **Batch**: click **Batch** at the top of the pane to open **From scope boxes**, choose the scope boxes, take the height from each scope box or leave it unbounded, and click **Create**.
- **Presets**: click **+** to save the levels and boundary.

To overwrite a preset with what is shown now, click **Save** on its row. Right-click a preset to **Rename** or **Delete** it.

Boundaries and presets are saved in the model, so your team gets them when you synchronize. In a workshared model, you cannot change a boundary or preset that another user is editing.

### Toolbar

Use **Undo** and **Redo** for filter and display changes. Use Revit's undo for cloud visibility changes. **Reset all** clears the filter and the pane's undo history, shows every point cloud and resets the display in the active view. **Show/Hide all** shows or hides every point cloud in the active view.

{: .note }
In a plan with an underlay, Revit may show a point cloud uncut when no filtered points lie between the plan's **Bottom** and **Cut plane**. The pane then grays out the cloud and says why. Remove the underlay or hide the cloud.

{: .note }
To use a keyboard shortcut, search for **New Boundary** in Revit's **Keyboard Shortcuts** dialog.

---
 
If you want to find out more about PointKit and explore detailed tutorials on how to use it, visit our YouTube channel. There, you'll find a series of videos that can help answer questions and improve your knowledge. Be sure to check it out and subscribe to keep up to date with our news and tips!
 
[DiRoots Channel](https://www.youtube.com/@DiRootsNews){: .btn .btn-di-orange }

<sub>Point cloud in the animations, except under Point Cloud Manager: "LiDAR point-cloud: George IV Bridge, National Library of Scotland", University of Edinburgh and National Library of Scotland, [doi.org/10.34812/6ch4-rp49](https://doi.org/10.34812/6ch4-rp49), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changed: thinned, rotated, recentred, cropped, recoloured, heights shifted and converted for PointKit.</sub>
