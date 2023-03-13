# Application Layout

The layout of the application can be customized by dragging window tabs into one of the five sections of the application. 

Use the menubar to add more instances of the window types, reset the layout, and open the project in another window. This can be useful when working on multiple screens. Tabs can also be closed in the center section. 

You can also adjust the color mode of the application by either changing the color mode of the system or setting it manually in the menubar.

# Window Types

## Configuration Window

Use the configuration window to add or delete computation methods.

Choose a computation method using the drop-down menus. 
The text box below the drop-down menus provides further information about the chosen methods. 
Press the _x_ button next to the configuration name to delete it from the list of current configurations.
Configurations will add new computation-specific parameters to the parameter window.

## Error Log Window

The error log window displays errors encountered during computations, configuring networks, if third-party tools are not installed, etc.
If you experience unexpected behavior, take a look at the error log. It might help you find the issue.

## Graph Window

Use the graph window to create the physical representation of the network.

To navigate around the canvas use the _right mouse button_.
Alternatively, you can use the _scroll-wheel_ to scroll vertically and _shift+scroll-wheel_ to scroll horizontally on Windows and macOS.

Toggle the plus button to add nodes.
Use the arrow button to create edges by connecting nodes.
Use the curved arrow button to create flows. Select nodes to set the path. Missing edges will be drawn automatically.
You can delete components of the canvas by pressing the delete button and clicking on the components. Deleting nodes will also delete connected edges and flows.
It is also possible to zoom in/out by pressing the according buttons or using _control+scroll-wheel_.
Use the second to last button to export an image of the graph as .pdf, .svg, .ps, .png, .jpeg, .tiff, .bmp, .psd, or .eps. Images are always exported in light-mode.
Lastly, use the run button to compute performance bounds based on the current configurations.

You can also change the layout of the graph using ''View'' -> ''Change Graph Layout'' in the menubar.
The network generation window can be used to create a network graph based on a variety of parameters or common graph structures.

## Information WIndow

The information window provides the option to include information about the configured network. You can use it to cite the source or to write some notes.