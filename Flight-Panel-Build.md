# Flight Panel

This flight panel build is intended to be as simple as possible and requires little to no prior knowledge.  This build is focused around integrating these panels with VIRPIL Desk Mounts for HOTAS.  While the specific dimensions of this guide are likely only relevant to the VIRPIL Desk Mount, modification for your use case should be trivial.

 ![test](https://virpil-controls.eu/pub/media/catalog/product/cache/ecd051e9670bd57df35c8f0b122d8aea/v/p/vpc-601_04.png# )

# Design

The end result is intended to produce back-lit flight panels. This design is two tone with a black layer over a white layer, this is entirely an aesthetic choice and black on black would simply require the use of black paint instead of white over the opaque dispersion layer.

# Materials

* Transparent 3mm Acrylic Sheet
* Opaque 3mm Acrylic Sheet
* Spray Paint
* Sand Paper

# Acrylic Prep

First step is to peal the protective layer off one side of your acrylic.  This side will need to be lightly sanded to allow paint to better adhere to the acrylic surface.  The image below shows the level to which I sanded each acrylic surface.

![Sanded Acrylic](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190115_205144.jpg)

It is a good idea to have a couple of smaller acrylic sections prepared along with your main sheets, both to practice your prep skills and to use these as test cuts for when you Laser Cut or CNC.  This is especially useful to make sure you get you button/switch holes sized correctly.

![Acrylic Sanding](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20181230_215151.jpg?raw=true)

Once sanded, clean and dry the acrylic surface in preparation for painting.  Your first major decision is colour scheme, this build uses a black layer on white, but black on black or any other colour combination is up to you.  The spray painting is self explanatory, simply follow the instructions on the can.  It is best to do multiple thin layers than to overdo it and end up with bubbles and smears.  One of the advantages of this build type is the painted layer is viewed through the transparent acrylic, so if you don't have much experience with spray paint it can still be quite forgiving.


# Reverse Cutting or Direct Cutting

Your second major decision is if you reverse engrave or not. The image below shows Reverse engraving on the left and Direct 
on the right.  Reverse engraving creates a gloss look and has the advantage of protecting the paint from accidental bangs and scratches.  

![Reverse or Direct Cutting](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190110_171039.jpg)

# Design
I used Inkscape to design my build, this is free software and as far as I know, compatible with all laser cutting services.  
I used [Laser Lab](https://www.laserlab.co.uk/) to do this cutting, my advice is to call whatever local service you can find.  The design I used can be found [HERE](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/ButtonBox1.svg)

# Test Cut
I would advise you do a test cut for your button holes, with your measured hole sizes and some slight variants as it can be difficult to measure precisely.

![Test Cut Panel](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190124_194239.jpg)

# Cutting Top Layer
The top most visible (in this case black) layer is reversed cut, what this means is the Inkscape image is flipped inside the cutting software.  The laser cutter I used had a setting specifically for 3mm Acrylic and this both cut the acrylic and engraved without burning the paint.

![Cutting](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190110_101530.jpg) 

# Back Dispersion layer
The rear layer in this build is opaque acrylic, in this case painted white.  This layer is cut and engraved normally (NOT reversed) using the same settings.
![Back Layer](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190122_191321.jpg)

# Building
Once cut, all that is needed is to thoroughly clear the debris created by the engraving process, if available I would use compressed air followed by a soft brush.  The engraving created a lot more debris than I initially thought it would but it did not stick and was easily cleared away.

Switch and button choice is all a personal decision, one thing I did experiment with was the variety of switch guards and backing plates that often come with switches and buttons.  This is all personal choice again and I have found myself alternating between very minimal clean panels and ones with lots of additional backing plates, it really just depends on the look you are going for.

![Button Guards](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190124_170908x.jpg)
 
This build sandwiches the paint layers between the Acrylic, as such they are not held together with any glue, and it is the switches and buttons themselves which hold them together.  My panels are rigidly held together but your mileage may vary.

![Throttle Panel](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190122_223528.jpg)

![Joystick Panel](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190124_202344.jpg)

# Final Fitting

All that is left is to do the final fitting into the HOTAS Mounts and test the back-lighting.

![Full System](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190124_203030.jpg)

![Complete Cockpit Setup](https://github.com/RandieBarsteward/Complete-Unified-Nested-Throttle-System/blob/master/Flight%20Panel/IMG_20190124_212008.jpg)

# Next Steps 

Now the panels are complete and the switches are fitted it is time to get them to register as inputs in Windows.  I currently use a Leo Bodnar [BU0836X 12-Bit Joystick Board](http://www.leobodnar.com/shop/index.php?main_page=product_info&cPath=94&products_id=180&zenid=518974a3aaaf0042db97b84333519c84) which is as simple as plugging in the card via USB and connecting the switches using thin 24AWG to 20AWG wire.

This guide will be updated shortly with both a short guide on the Leo Bodnar, although I intend to remove this board and move to use an Arduino which is cheaper and will feed into the upcoming back-lighting solution (which will also be added to this guide).

Questions or comments are welcome here or on [this Reddit Post.](https://www.reddit.com/r/starcitizen/comments/ajgzco/control_panel_button_box_build_guide/)

I hope this helps or inspires people for their own builds.