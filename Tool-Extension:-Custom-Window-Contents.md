If you want to create another content window, you can easily do this as follows:

Create a new class for your content window and inherit from DraggableWidget. The following example shows the implementation of the GraphWindow:

```python
import customtkinter as ctk 

class GraphWindow(ctk.CTkFrame, DraggableWidget):

    def __init__(self, root_window):
        super().__init__(root_window)
        self.columnconfigure(0, weight=1)
        self.controller = controller
        self.network = network
        self.rowconfigure(0, weight=1)

        self.graph_canvas = GraphCanvas(self, controller, network)
        self.graph_canvas.grid(column=0, row=0, sticky="news")
        self.button_bar = ButtonBar(self, self.graph_canvas)
        self.button_bar.grid(column=0, row=0, sticky="n", pady=2)
        self.graph_canvas.button_bar = self.button_bar
```

Next you'll need to implement the abstract methods of DraggableWidget:

```python
    def _clone(self, new_parent: Widget) -> Widget:
        graph_window = GraphWindow(new_parent, self.controller, self.graph_canvas.observed_subject)

        # top left displayed corner of old canvas
        old_x_canvas = self.graph_canvas.canvasx(self.graph_canvas.winfo_width() / 2)
        old_y_canvas = self.graph_canvas.canvasy(self.graph_canvas.winfo_height() / 2)
        old_x_model, old_y_model = self.graph_canvas.coords_canvas_to_model(old_x_canvas, old_y_canvas)

        # zoom into new canvas
        graph_window.graph_canvas.zoom_to(self.graph_canvas.scale_factor)

        # move canvas to old position
        # use different screen mid as canvas is not yet drawn with correct width / height
        canvas_mid_x = int(graph_window.graph_canvas.canvasx(new_parent.winfo_width() / 2))
        canvas_mid_y = int(graph_window.graph_canvas.canvasy(new_parent.winfo_height() / 2))
        graph_window.graph_canvas.move_canvas_to(old_x_model, old_y_model, canvas_mid_x, canvas_mid_y)

        return graph_window

    def end_life(self):
        self.graph_canvas.observed_subject.unsubscribe(self.graph_canvas)
        for node in self.graph_canvas.node_views:
            self.graph_canvas.node_views[node].delete_from_canvas()
```

\_clone and end_life are called when the window is dragged and thus destroyed in the old tab and restored in the new position. \_clone it is responsible for restoring the current state of the widget, end_life on the other hand is responsible for destroying references and unsubscribing before the window is destroyed. In this example we want to use the \_clone method to return a new GraphWindow which already has the correct zoom factor and the correct canvas position. The end_life method makes sure that e.g. components like the canvas unsubscribe all of their subjects.

For more information on (un)subscribing subjects, see [Observer Pattern](https://github.com/Moni5656/npba/wiki/Tool-Extension:-Observer-Pattern).

To add the new content window to the application, you need to append it to a certain position in the LayoutWindow. This can be done by adding the following line to the add_default:window_contents method in GUI:

```python
  self.frame.add_content(LayoutWindow.Position.Center,
                               GraphWindow(parent_1, self.controller, self.model.network), "Graph")
```

The first parameter is the position in the layout. Possible options are: Center, TopLeft, TopRight, BottomLeft, BottomRight. The second parameter is your new content window, and the last parameter is the according tab label.

Since content windows can be closed when placed in the center window, remember to add an option in the menubar to add a new/ multiple instances of your content window. To do this create a method in GUI, adding the content window to a position of your choice. For the GraphWindow example this could look as follows:

```python
    def add_graph_view(self):
        """
        Adds the graph view into the notebook.
        """
        parent = self.frame.get_container_parent_at(LayoutWindow.Position.Center)
        self.frame.add_content(LayoutWindow.Position.Center,
                               GraphWindow(parent, self.controller, self.model.network), "Graph")
```

Now go to the Menubar class and append your content window to the list of available_views in the add_commands method as follows:

```python
        available_views = [('Project', self.root_window.add_project_view),
                           ('Parameter', self.root_window.add_configuration_view),
                           ('Results', self.root_window.add_result_view),
                           ('Plots', self.root_window.add_plot_view), ('Graph', self.root_window.add_graph_view)]
```

For a more detailed explanation of the menubar, see [Menubar](Tool Extension: Menubar).