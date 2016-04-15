**Data Exchange Format** (DXF) is designed to allow for cross-compatibility between CAD programs. It's stored in ascii format, so you can open it in notepad, edit it, and then view it in AutoCAD. Or, make a program to do that for you. Here's the DXF file that's made by AutoCAD LT 2016 when you start a new drawing and immediately save as .dxf: [Blank AutoCAD Dxf](BlankAutoCadDxf.dxf).

The best resource for understanding how DXF works is AutoCAD's extensive [DXF Reference Guide](http://images.autodesk.com/adsk/files/autocad_2012_pdf_dxf-reference_enu.pdf), (though even that leaves a lot of unanswered questions).  
Key points:
* Dxf is just a long list of key-value pairs, where each key (called a "group code") is some integer, and the values are integers, floats, strings, etc.  
* The pairs are structured in an object-oriented fashion.  
* Every object is given a unique ID or "handle", represented by a hex value.

Here's an example object (it won't actually work):  

    0        // 0 group code indicates the start of a new object
    SHAPE    // The object type
    5        // 5 group code indicates the handle
    3A6      // The handle
    2        // 2 group code indicates the name of the object
    MyShape  // The name (Most objects don't actually have names)
    10       // 10 group code indicates an x-coordinate
    1.5      // The x-value
    20       // 20 group code indicates a y-coordinate
    3.0      // The y-value

## Sections of a DXF File:
Excerpt from the Reference Guide:  
(note that DxfCreator excludes the Classes and Thumbnailimage sections completely)

> The overall organization of a DXF file is as follows:  
* HEADER section. Contains general information about the drawing. It consists
of an AutoCAD database version number and a number of system variables.
Each parameter contains a variable name and its associated value.  
* CLASSES section. Holds the information for application-defined classes,
whose instances appear in the BLOCKS, ENTITIES, and OBJECTS sections
of the database. A class definition is permanently fixed in class hierarchy.  
* TABLES section.Contains definitions for the following symbol tables:  
  - APPID (application identification table)  
  - BLOCK_RECORD (block reference table)  
  - DIMSTYLE (dimension style table)  
  - LAYER (layer table)  
  - LTYPE (linetype table)  
  - STYLE (text style table)  
  - UCS (user coordinate system table)  
  - VIEW (view table)  
  - VPORT (viewport configuration table)  
* BLOCKS section. Contains block definition and drawing entities that make
up each block reference in the drawing.  
* ENTITIES section. Contains the graphical objects (entities) in the drawing,
including block references (insert entities).  
* OBJECTS section. Contains the nongraphical objects in the drawing. All
objects that are not entities or symbol table records or symbol tables are
stored in this section. Examples of entries in the OBJECTS section are
dictionaries that contain mline styles and groups.  
* THUMBNAILIMAGE section. Contains the preview image data for the drawing.
This section is optional.  


    
    
    
     
    
 



