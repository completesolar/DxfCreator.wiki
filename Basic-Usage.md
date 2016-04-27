Using DxfCreator is designed to be as easy as possible.  

Note that all measurements in DxfCreator are in inches, and all angles are in degrees.

####Setup

You'll need two classes: [Drawing](Drawing-Class) and [DxfConverter](DxfConverter-Class).  
We separated them into two so that the Drawings you define could in the future be converted into different formats as well.

    use DxfCreator\Drawing\Drawing;
    use DxfCreator\Dxf\DxfConverter;

####Define your drawing

The [Drawing](Drawing-Class) class contains a number of useful methods for adding objects to your drawing. For example, to draw a 2" x 3" rectangle in the model space at the origin, you would write this:

    $drawing = new Drawing();
    $drawing->drawRectangle("model", 0, 0, 2, 3);

Or you can add a page (ie. layout) and add your rectangle there:

    $page = $drawing->addPage("Page 1");
    $drawing->drawRectangle($page, 0, 0, 2, 3);

The variable $page becomes an object reference for "Page 1", and is used when adding objects to the page, as seen above.

The following two commands are functionally identical, and will add the text "Hello World" to "My First Page" at point (5.0, 5.0) with a height of 0.2 inches:

    $drawing->drawText($page1, "Hello world", 5.0, 5.0, 0.2);                // Option 1
    $drawing->pages[$page1]->add(new Text("Hello world", 5.0, 5.0, 0.2));    // Option 2  

Any time you create a new object or page, you can modify the properties by passing in an array of options. The available options change depending on the shape, and a documented list can be found [here](Options).  
Here is an example using the options:  

    $drawing = new Drawing();
    $page1 = $drawing->addPage("My First Page", ["xLength" => 10.0, "yLength" => 10.0]);
    $drawing->drawCircle($page1, 2.0, 5.0, 5.0, ["fillColor" => "green"]); 
    $drawing->drawText($page1, "Hello world", 5.0, 5.0, 0.2, ["alignment" => "middle center", "lineColor" => "red"]);
     
We've changed the dimensions of our page, and "Hello World" will be red, centered over top of a green circle with a radius of 2.0 inches.

####Save to DXF
Now use the [DxfConverter](DxfConverter-Class) object to save the Drawing as a .dxf file.

    $dxf = new DxfConverter($drawing);
    $dxf->save('C:\myFirstDxf.dxf');

Open it up in AutoCAD, or maybe even a different DXF viewer and take a look. (Note that not all CAD programs will handle DXF files in the same way).

