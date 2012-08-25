# SOP_Star

Goto the proper location:

`cd $Houdini_HDK_Examples/SOP/`

Compile the source code to a **shared library** (using the **-e** option of **hcustom** to actually see where the resulting .so/.dylib/.dll will go):

`hcustom -e SOP_Star.C`

Start **Houdini**, create a **Geometry** node, and replace the standard **File SOP** by the newly created **Star SOP** (use the **TAB Menu** and just type **Star** to find it):

![Using the SOP_Star within Houdini](http://www.janwalter.com/Houdini/HDK/img/SOP_Star_in_Houdini.png)