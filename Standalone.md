In the following we assume that you have downloaded the source code of this repository and set an environment variable called **Houdini_HDK_Examples** to point to that location, e.g. with:

`setenv Houdini_HDK_Examples ~/git/github/Houdini_HDK_Examples`

# geoisosurface

Goto the proper location:

`cd $Houdini_HDK_Examples/standalone/`

Compile the source code to a **standalone application** (using the **-s** option of **hcustom**):

`hcustom -s geoisosurface.C`

Run the resulting executable:

`./geoisosurface`

Display the resulting **BGEO** file:

`gplay sphere.bgeo`

![Display the sphere.bgeo file with gplay](http://www.janwalter.com/Houdini/HDK/img/geoisosurface_in_gplay.png)

# gengeovolume

Goto the proper location:

`cd $Houdini_HDK_Examples/standalone/`

Compile the source code to a **standalone application** (using the **-s** option of **hcustom**):

`hcustom -s gengeovolume.C`

Run the resulting executable:

`./gengeovolume > volume.bgeo`

Start **Houdini**, create a **Geometry** node, and make the standard **File SOP** load the **volume.bgeo** you just created:

![Loading the 16x16x16 voxel field into Houdini](http://www.janwalter.com/Houdini/HDK/img/gengeovolume_in_Houdini.png)