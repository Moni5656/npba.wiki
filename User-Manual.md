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

## Menubar

The ''File'' option of the menubar offers common commands like creating a new project, loading an existing project, exporting the current project, opening the current model in another window, and closing the project.

The ''View'' option provides the following commands:

* Add Window: Provides the option to add another instance of one of all of the window types.
* Change Appearance Mode: Option to change the appearance mode manually. By default, it adapts to the color mode of the system.
* Change Graph Layout: Choose a graph sorting algorithm from the layout module provided by [NetworkX](https://networkx.org/documentation/stable/index.html).
* Default Application Layout: Resets the application layout to its default layout.

## Network Generator Window

Use the network generation window to generate random networks.

The ''Basic'' tab generates a network based on parameter values. Using identical values in combination with a seed will create the same network.

The ''Advanced: NetworkX'' tab provides a variety of network structures based on the graph generators module by [NetworkX](https://networkx.org/). The information text box displays the documentation of a given method.

The ''Flows'' tab adds flows based on parameters to an existing graph.

## Parameter Window

Use the parameter window to configure basic parameters of the components like:

- name
- default and highlight color of a flow
- canvas coordinates

When entering invalid values, the entry borders turn red. Check the error log window for more information. Press _escape_ to reset the entry to the last valid value.

You can also adjust computation-specific parameters after adding configurations in the configuration window.

## Plot Window

The plot window generates plots automatically after completing a computation. 
Plots are divided into tabs based on the computation method and run.
You can use the button bar below the plot to navigate around it, zoom in/out, or export it.

## Project Window

The project window displays every existing component of the project grouped by the component type.
The current version supports one network consisting of nodes, edges, and flows.

Click on components to see their parameters in the parameter window.
Select multiple items by pressing _shift+left mouse button_ or add items to the selection with _command+left mouse button_.
Double-click a component to rename it. Press _return_ to submit the change.