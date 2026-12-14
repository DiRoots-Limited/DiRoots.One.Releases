---
layout: default
title: SectionBoxer
parent: SectionBoxer
nav_exclude: true
nav_order: 1
---

<span id="sectionboxer"></span>

# SectionBoxer
{: .no_toc }
Quickly create a section box from selected elements, with a buffer and optionally into a new view, to help you better inspect or manipulate those elements in isolation.
This tool allows you to create a section box from the selected elements. To use it, follow these steps:

1. Open SectionBoxer from the DiRootsOne tab or the Modify tab.
   
2. Select elements in your model, you can also select them before opening the tool.
   ![Section Boxer UI](../../../assets/images/SectionBoxer/SB-Window.png)

   <sub>Note: the version on the image may not reflect the [latest version of SectionBoxer/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>
   
3. Configure the available options before applying:
   - Select 3D View: Choose the 3D view to apply the section box, or to be duplicated.
   - Offset buffer from selection bounding box: Add a buffer around the bounding box of the selected elements. Type the value the way you type lengths in Revit, with or without a unit; a value without a unit uses the project units.
   - Duplicate Selected View: Create a new view before applying the section box, keeping the original view unchanged. The tool will automatically suggest a name (e.g. “3D Copy 01”).  
   - Isolate Selected Elements: Apply a temporary Isolate to the selected elements in the target view. This option is disabled when only elements from linked models are selected, because Revit isolates a link only as a whole.
   - Close after applying: Close the window once the section box is created.

4. Click Apply to create the section box from the aggregate bounding box of the selected elements.
   Note: The tool saves your settings on close and restores them on next launch.

   ![Section Boxer Showcase](../../../assets/images/SectionBoxer/SB-ShowCase.gif)

   <sub>Note: the version on the image may not reflect the [latest version of SectionBoxer/DiRootsOne](https://diroots.com/revit-plugins/dirootsone/).</sub>
