###Options

#####Quick Links

[alignment](#alignment)  
[angle](#angle)  
[bold](#bold)  
[closed](#closed)  
[cutouts](#cutouts)  
[fillColor](#fillcolor)  
[fillScale](#fillscale)  
[fillType](#filltype)  
[fillWeight](#fillweight)  
[font](#font)  
[italic](#italic)  
[layer](#layer)  
[lineColor](#linecolor)  
[lineType](#linetype)  
[lineWeight](#lineweight)  
[rotationPoint](#rotationpoint)  
[underline](#underline)  

---

**Options** are key-value pairs which can be used to assign attributes to shapes in a Drawing. The options available vary by object, and a list specific to each object can be found in the documentation for the Drawing class.

_mixed_ <a name="alignment">**alignment**</a>  

Sets the horizontal and vertical justification of Text and Mtext. For example, if `["alignment" => "middle center"]` the text will be centered horizontally and vertically on the (x, y) position given.  
Accepted values:
- "top left" or 1
- "top center" or 2
- "top right" or 3
- "middle left" or 4
- "middle center" or 5
- "middle right" or 6
- "bottom left" or 7
- "bottom center" or 8
- "bottom right" or 9

_number_ <a name="angle">**angle**</a>  

Rotates an object counter-clockwise by the given angle in degrees. Default is 0.

_boolean_ <a name="bold">**bold**</a>  

Indicates whether MText is bold. Default is **false**. To bold only a portion of text, see MText Formatting.

_boolean_ <a name="closed">**closed**</a>  

Indicates whether a polygon's last point should link to its first point, forming a closed object. Default is **true**.

_array_ <a name="cutouts">**cutouts**</a>

An array of object references which lie inside the bounds of the current object. Used in combination with a fill, only the space lying inside the current object and outside the objects referenced in the cutouts array will be filled in. Putting a shape in the cutouts array which crosses the bounds of the current object or which lies outside of it completely may cause an error.
   
_mixed_ <a name="fillcolor">**fillColor**</a>

Fills in an object with a specific color. Default is "none".  
See [lineColor](#linecolor) for accepted values.

_number_ <a name="fillscale">**fillScale**</a>

Indicates the size of a pattern fill. Default is 1.0.  

_mixed_ <a name="filltype">**fillType**</a>  

Indicates the fill pattern. Default is "solid".  
Accepted values:
- "none" or 0  
- "solid" or 1  
- "ansi31" or 2 (a diagonal hatch pattern).

_number_ <a name="fillweight">**fillWeight**</a>

Indicates the relative thickness of lines in a fill pattern (such as ansi31). Default is 0.13.  
See [lineWeight](#lineweight) for accepted values.

_string_ <a name="font">**font**</a>

Indicates the font of MText. Default is "Arial".  
Accepted values are any font in AutoCAD's font files.  

_boolean_ <a name="italic">**italic**</a>

Indicates whether MText is italic. Default is **false**. To italicize only a portion of text, see MText Formatting.  

_mixed_ <a name="layer">**layer**</a>  

Assigns the object to a layer. Default is 0.

_mixed_ <a name="linecolor">**lineColor**</a>

Indicates the line color for an object (also used to change the color of Text and MText). If an empty string, the line color will be assigned by layer. Default is "".  
Accepted values:
- An integer between 0 and 255, corresponding to the AutoCAD color index.
- "black" or 0
- "red" or 1
- "yellow" or 2
- "green" or 3
- "cyan" or 4
- "blue" or 5
- "violet" or 6
- "visible" or 7 (appears white in model space, and black on a page)
- "gray" or 8
- "light_gray" or 9
- "white" or 255 (appears gray on a page for visibilty, but prints white)

_mixed_ <a name="linetype">**lineType**</a>  

Assigns a pattern to an object's outline. If an empty string, the line type will be assigned by layer. Default is "".  
Accepted values (hyphens and underscores are interchangeable):
- "solid" or 0
- "-" or 1
- "- " or 2
- "." or 3
- "-." or 4
- "--." or 5

_number_ <a name="lineweight">**lineWeight**</a>  

Indicates the relative thickness of an object's outline. If an empty string, the line weight will be assigned by layer. Default is "".  
AutoCAD only allows specific line weights, however any number can be indicated, and the closest possible line weight will be assigned. A line with weight 0.0 will appear on screen, but will not be printed. A given line weight lying between 0.0 and 0.05 will be assigned 0.05.  
Possible line weights:
- 0.0
- 0.05
- 0.09
- 0.13
- 0.15
- 0.18
- 0.2
- 0.25
- 0.3
- 0.35
- 0.4
- 0.5
- 0.53
- 0.6
- 0.7
- 0.8
- 0.9
- 1.0
- 1.06
- 1.2
- 1.4
- 1.58
- 2.0
- 2.11

_array_ <a name="rotationpoint">**rotationPoint**</a>  

Set the point of rotation relative to the object. Default is the center point.  
For example, to have the object rotate around its bottom left corner, put `["rotationPoint" => [0, 0]]`.

_boolean_ <a name="underline">**underline**</a>  

Indicates whether MText is underlined. Default is **false**. To underline only a portion of text, see MText Formatting.