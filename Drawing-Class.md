###Drawing 

    use DxfCreator\Drawing\Drawing;

#####Properties

[BlockDefinitionFile](#blockdefinitionfile)[ ] blockDefinitionFiles  
[CustomBlockDefinition](#customblockdefinition)[ ] customBlockDefinitions  
[Layer](#layer)[ ] layers  
[Page](#page) modelSpace  
[Page](#page)[ ] pages  

#####Methods

[__construct](#construct)  
[addPage](#addpage)  
[defineBlock](#defineblock)  
[defineLayer](#definelayer)   
[drawCircle](#drawcircle)   
[drawLine](#drawline)  
[drawMText](#drawmtext)  
[drawPolygon](#drawpolygon)  
[drawRectangle](#drawrectangle)  
[drawText](#drawtext)  
[drawViewport](#drawviewport)  
[insertBlock](#insertblock)  
[insertBlockDefinitionFile](#insertblockdefinitionfile)  
[insertImage](#insertimage)  
[insertPdf](#insertpdf)  

---
The **Drawing** class is the principle object in the DxfCreator library, and represents the AutoCAD file. Use its methods to draw shapes and create pages (ie. layouts). To finally save your drawing as a .dxf file, use the DxfConverter class.

You can modify the public properties of the Drawing class directly if you want, but you don't need to. Just use the methods provided to build up your drawings.

All the methods that add objects to your drawing return an integer. For instance, [addPage](#addpage) returns the index of the new page in the `$drawing->pages` array. It is used to add objects to that page (see [basic usage](Basic-Usage)). The other methods return the index of the new object in that specific page's Page->content array. Usually these indices can be ignored. They are only used if you want to [define a custom block](#defineblock), or fill in the area between two shapes (ie. such as a square with a hole in it). See [cutouts](Options#cutouts) for more details on that. 

####Methods
_null_ <a name="construct">**__construct**</a>()

_int_ <a name="addpage">**addPage**</a>(_string_ $name [, _array_ $options])
- Options:  
  - marginBottom
  - marginLeft
  - marginRight
  - marginTop  
  - xLength
  - yLength

_null_ <a name="defineblock">**defineBlock**</a>(_string_ $name, _array_ $shapes, _int_ $fromPage, _number_ $x, _number_ $y)  
- By defining a block, you can insert groups of shapes into different parts of your drawing as many times as you want.
- This method creates a [CustomBlockDefinition](#customblockdefinition) which is added to the `$drawing->customBlockDefinitions` property.
- If the block you want to use is defined in a [BlockDefinitionFile](#blockdefinitionfile), then you don't need to define it again.
- The shapes array is made by drawing some shapes on an arbitrary page and capturing the integer pointers in an array.
- fromPage is the pointer to the page where the shapes were drawn (they must all be in the same page).
- (x, y) will be used as the base point for the block.
- After calling defineBlock, all the shapes in the block will have been removed from the page's contents array. This does not affect the indices of other objects on the page.
- Blocks cannot include images or Pdfs
- As far as I know, blocks cannot include other inserted blocks.
- To insert the block, use [insertBlock](#insertblock).

_null_ <a name="definelayer">**defineLayer**</a>(_string_ $name[, _array_ $options])  
- See [Layer](#layer) for more details.  
- Options:  
  - [lineColor](Options#linecolor)  
  - [lineType](Options#linetype)  
  - [lineWeight](Options#lineweight)  

_int_ <a name="drawcircle">**drawCircle**</a>(_int_ $page, _number_ $radius, _number_ $x, _number_ $y [, _array_ $options])  
- (x, y) is the center of the circle.  
- Options:  
  - [layer](Options#layer)  
  - [lineColor](Options#linecolor)  
  - [lineType](Options#linetype)  
  - [lineWeight](Options#lineweight)  

_int_ <a name="drawline">**drawLine**</a>(_int_ $page, _number_ $x1, _number_ $y1, _number_ $x2, _number_ $y2 [, _array_ $options])  
- (x1, y1) is the beginning, and (x2, y2) is the end. The orientation doesn't matter.
- This method just creates an open polygon with one line segment.
- To draw a polyline (multiple connected lines), use [drawPolygon](#drawpolygon) with option ["closed" => false].  
- Options:  
  - [layer](Options#layer)  
  - [lineColor](Options#linecolor)  
  - [lineType](Options#linetype)  
  - [lineWeight](Options#lineweight)  

_int_ <a name="drawmtext">**drawMText**</a>(_int_ $page, _string_ $text, _number_ $x, _number_ $y, _number_ $lineHeight [, _number_ $width [, _array_ $options]])  
- This is paragraph text, but can be used as single-line as well. Most of the time this is the preferred text option.
- You can specify a width to have the text automatically wrap.  
- Options:  
  - [alignment](Options#alignment)
  - [bold](Options#bold)
  - [font](Options#font)
  - [italic](Options#italic)
  - [layer](Options#layer)  
  - [lineColor](Options#linecolor)  
  - [lineType](Options#linetype)  
  - [lineWeight](Options#lineweight) 
  - [underline](Options#underline)

_int_ <a name="drawpolygon">**drawPolygon**</a>(_int_ $page, _array_ $points [, _array_ $options])  
- Each element in the points array should be an array of [0 => x, 1 => y]. They should be in connecting order.
- There is no need to include the first point again at the end. By default the polygon will close itself.  
- Options:  
  - [closed](Options#closed)
  - [cutouts](Options#cutouts)
  - [fillColor](Options#fillcolor)
  - [fillScale](Options#fillscale)
  - [fillType](Options#filltype)
  - [fillWeight](Options#fillweight)
  - [layer](Options#layer)  
  - [lineColor](#linecolor)  
  - [lineType](Options#linetype)  
  - [lineWeight](Options#lineweight)   

_int_ <a name="drawrectangle">**drawRectangle**</a>(_int_ $page, _number_ $x1, _number_ $y1, _number_ $x2, _number_ $y2 [, _array_ $options])  
- This method is provided as a convenience, as it just creates a Polygon object.  
- (x1, y1) is one corner, and (x2, y2) is the opposite corner. The orientation doesn't matter.  
- See [drawPolygon](#drawpolygon) for available options.  

_int_ <a name="drawtext">**drawText**</a>(_int_ $page, _string_ $text, _number_ $x, _number_ $y, _number_ $lineHeight [, _array_ $options])  
- This is single-line text, and doesn't have many formatting features. Most of the time [drawMText](#drawmtext) is a better option.  
- Options:  
  - [alignment](Options#alignment)
  - [angle](Options#angle)
  - [layer](Options#layer)  
  - [lineColor](Options#linecolor)  
  - [lineType](Options#linetype)  
  - [lineWeight](Options#lineweight)

_int_ <a name="drawviewport">**drawViewport**</a>(_int_ $page, _number_ $x1, _number_ $y1, _number_ $x2, _number_ $y2, _number_ $viewCenterX, _number_ $viewCenterY, _number_ $viewHeight[, _array_ $frozenLayers[, _int_ $layer]])  
- (x1, y1) is one corner of the viewport in paper space, and (x2, y2) is the opposite corner.  
- (viewCenterX, viewCenterY) is the point in model space which will be centered in the viewport.  
- The viewHeight is the height in model space which will be shown in the view (determines the scale).  
- Add the name of a layer to frozenLayers in order to hide that layer in the viewport.  
- Use the layer option to put the viewport on a specific layer.

_int_ <a name="insertblock">**insertBlock**</a>(_int_ $page, _string_ $name, _number_ $x, _number_ $y, _number_ $scale [, _array_ $options])  
- Only blocks that have already been defined can be inserted, either in a [BlockDefinitionFile](#blockdefinitionfile), or through [defineBlock](#defineblock).  
- The name must be the exact name of the block.
- (x, y) will be the position of whatever basepoint is defined for the block.  
- Options:  
  - [angle](Options#angle)
  - [layer](Options#layer)  

_null_ <a name="insertblockdefinitionfile">**insertBlockDefinitionFile**</a>(_string_ $filepath [, _array_ $names])   
- To use this, just save an AutoCAD file as .dxf. Then when you import it, you will have access to any block defined inside.  
- If the names array is included, only blocks whose names are in the array will be imported into the Drawing. Otherwise all blocks will be included.  
- This feature isn't perfect, and can't handle all types of objects. If a block definition file has any unexpected features, the Drawing might crash upon opening. If this happens you can usually hunt down the problem through process of elimination and modify the block slightly to fix the problem.  

_int_ <a name="insertimage">**insertImage**</a>(_int_ $page, _string_ $filepath, _number_ $x, _number_ $y, _number_ $width [, _array_ $options])  
- In contrast to how Pdfs work, with images you need to specify a width, and it will scale automatically.  
- Options:  
  - [angle](Options#angle)
  - [layer](Options#layer) 
  - [rotationPoint](Options#rotationpoint)  

_int_ <a name="insertpdf">**insertPdf**</a>(_int_ $page, _string_ $filepath, _int_ $pdfPage, _number_ $x, _number_ $y, _number_ $scale [, _array_ $options])  
- pdfPage is the page number of the Pdf file that you want to import. Multiple pages must be imported separately.
- If you want the Pdf to be a specific size in the drawing, you will need to figure out the original size of the Pdf, and scale it appropriately.  
- Options:  
  - [layer](Options#layer)

---
#####BlockDefinitionFile  

Each BlockDefinitionFile contains a reference to an external .dxf file. It is instantiated by calling `$drawing->insertBlockDefinitionFile()`. Any blocks which are defined within the external .dxf file will be accessible to use within the drawing. Insert an external block by calling [insertBlock](#insertblock) with the name of the block. Content within the external file such as layouts, objects, and inserted blocks will be ignored. When a drawing is saved using DxfConverter, the external blocks are retrieved and defined inside the newly generated file. Therefore the new file is not dependent on the externally referenced .dxf files. Sometimes content within an external block definition will not be compatible with DxfCreator and may cause a fatal error, even if that block is never inserted on a page. This can be fixed by opening the external file, determining the object in the block which is causing the issue (often through process of elimination), removing it, and regenerating the new .dxf file.

#####CustomBlockDefinition  

A CustomBlockDefinition object is created when a new block is defined within DxfCreator itself, instead of being retrieved from an external .dxf file (see [BlockDefinitionFile](#blockdefinitionfile)). A CustomBlockDefinition is created by calling [defineBlock](#defineblock). Insert a block by calling [insertBlock](#insertblock) with the name of the block.

#####Layer

Layers are created by calling [defineLayer](#definelayer). You can assign a lineColor, lineType, and lineWeight to a layer. All objects placed on that layer will have those same attributes by default. You can also freeze (ie. hide) certain layers in certain [viewports](#defineviewport). By default, the Drawing class has a layer called 0, and all objects are assigned to this layer unless specified otherwise. You can override the layer defaults for a given object within the options array.

#####Page

Pages are created by calling [addPage](#addpage). Pages correspond to layouts in AutoCAD. The default page size is 17" x 11". All measurements are in inches. A Drawing also has a Page corresponding to the model space. To add objects to the model space, use "model" as the $page variable (ie. `$drawing->drawRectangle("model", 1, 1, 2, 2)`.  


   