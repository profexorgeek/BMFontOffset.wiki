# BMFontOffset
BMFontOffset is a very simple application that allows users to add offsets to the X and Y position of font characters. The most common use case is game developers that want to combine multiple bitmap fonts onto a single spritesheet for rendering efficiency.

## How to use BMFontOffset
* Create bitmap fonts using a tool like [Angelcode BMFont](http://www.angelcode.com/products/bmfont/)
* Use a tool such as Photoshop to combine the resulting font image files into a single spritesheet
* Record the offsets for each font file from the top left corner of the spritesheet
* Build this tool and use it to update the XY positions of each character in the font file
* Manually edit the image path in the .fnt file to point to your spritesheet
* Now all fnt files reference the same spritesheet and each character has been offset so it renders correctly

### Commandline Syntax
`BMFontOffset sourceFont.fnt 123 456 destinationFont.fnt`

The above command will offset each character in sourceFont by 123 pixels on the X axis, 456 pixels on the Y axis and save the updated font to destinationFont.fnt
