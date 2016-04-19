###The essentials

Using DxfCreator is designed to be as easy as possible.

You'll need two classes: Drawing and DxfConverter.  
We separated them into two so that the Drawings you define could in the future be converted into different formats as well.

    use DxfCreator\Drawing;
    use DxfCreator\DxfConverter;

The first thing to do is always add a page. If you try to open a DxfCreator drawing with no pages in AutoCAD, it crashes.

    $drawing = new Drawing();
    $page1 = $drawing->addPage("My First Page"); // $page1 becomes a pointer for adding shapes

The following two commands are functionally identical, and will add the text "Hello World" to "My First Page" at point (0.0, 0.0) with a height of 0.2 inches:

    $drawing->drawText($page1, "Hello world", 0.0, 0.0, 0.2);                // Option 1
    $drawing->pages[$page1]->add(new Text("Hello world", 0.0, 0.0, 0.2));    // Option 2

Just like when we added a page to the drawing, when objects are added to a page, a pointer to the object is returned and can be used to create blocks, or cut holes in fills. Usually we'll just ignore it, but here's an example:
 
    // Capturing the object pointer
    $helloWorldText = $drawing->drawText($page1, "Hello world", 0.0, 0.0, 0.2);   

Any time you create a new object or page, you can modify the properties by passing in an array of options. The available options change depending on the shape, and a documented list can be found here **<= ADD LINK HERE**. 

    $drawing = new Drawing();
    $page1 = $drawing->addPage("My First Page", ["xLength" => 11.0, "yLength" => 17.0]);
    $drawing->drawText($page1, "Hello world", 0.0, 0.0, 0.2, ["alignment" => "middle center", "lineColor" => "red"]);

Now we've changed the dimensions of our page, and "Hello World" will be centered on the origin, colored red.