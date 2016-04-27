#####AutoCAD format codes
AutoCAD provides some useful formatting characters for formatting text inside a dxf file. We have made the simpler operations (such as underline and italics) intuitive using MText options. However, you can also use AutoCAD's format characters directly in your text string to get more complex options.  
Here are three useful references that cover most of these codes:  
1. [AutoCAD's Format Codes page](http://docs.autodesk.com/ACD/2010/ENU/AutoCAD%202010%20User%20Documentation/index.html?url=WS1a9193826455f5ffa23ce210c4a30acaf-63b9.htm,topicNumber=d0e123454)  
2. [A handy image reference](http://www.theswamp.org/screens/leemac/Formatting%20Codes.png)  
3. [A forum post with some more](http://www.cadforum.cz/cadforum_en/text-formatting-codes-in-mtext-objects-tip8640)  

So according to these specs you can, for example, underline only a portion of a string by wrapping it in the \L and \l characters. To make a portion of a string bold or italic it is a little more complicated. You can put together something that looks like:  
    
    'This is not bold\fArial|b1|i0|c0|p0;This is bold\fArial|b0|i0|c0|p0;This is not bold'


#####DxfCreator format codes 
This package adds:
* Bullet point: \\-  
It does not create a true bulleted list, though it can imitate one, it just adds a round bullet symbol wherever indicated.

#####Whitespace characters

DxfCreator will automatically convert special characters \r\n, \r, and \n into AutoCAD's newline character, and \t into AutoCAD's tab character.

#####Escaping format codes
AutoCAD includes a way to escape a format code by preceding it with a \\, much like PHP's escape codes. (DxfCreator format codes can also be escaped in the same way.) Because of this, keep in mind that the backslashes will be getting parsed by the PHP string engine, and then afterwards by the AutoCAD string engine. PHP treats "\\L", "\\\\L", '\\L', and '\\\\L' all as literal \\L, and behaves the same way for all non-special characters (see [PHP's special characters](http://php.net/manual/en/language.types.string.php)). So to have a literal '\\L' in your AutoCAD document, it is necessary to write one of the following in PHP "\\\\\\L", "\\\\\\\\L", '\\\\\\L', or '\\\\\\\\L'.

In order to avoid issues with dynamic text being misinterpreted as formatting, replace all instances of '\\' with '\\\\' and '{' or '}' with '\\{' and \\}' 

