# Appearance Mode

The application can be changed to light/dark/system mode in the menubar by going to ''View'' -> ''Change Appearance Mode''. The default mode is system, adjusting to the current system appearance mode. The default mode can be changed by setting following line in the **init** method of the GUI class:

```python
ctk.set_appearance_mode("system") # available options: dark, light, and system
```

You can change the color theme by either using the custom_theme.json file in the project or creating a new theme from scratch. For creating a new theme, copy the contents of the custom_theme.json and change the values to your needs. Then pass the path to your json file in the following line in the **init** method of the GUI class:

```python
ctk.set_default_color_theme("View/GUI/custom_theme.json")
```

You can append new color values to the json file, by giving them a name and an array of two colors, one for the light and one for the dark mode.

You can apply the colors to a widget in an existing CustomTkinter application as follows:

```python
from customtkinter import AppearanceModeTracker, ThemeManager

appearance_mode = AppearanceModeTracker.get_mode() # gets the current appearance mode 
AppearanceModeTracker.add(set_appearance_mode, self) # when the appearance mode is changed, the set_appearance_mode method will be called

def set_appearance_mode(self, mode: str):
    if mode.lower() == "dark":
        self.appearance_mode = 1
    else:
        self.appearance_mode = 0
    
    # now apply changes to your widget e.g.:
    bg = ThemeManager.single_color(ThemeManager.theme["color"]["frame_high"], self.appearance_mode) # this will use the colors defined as "frame high" in the json file
    frame.configure(background=bg) 
```

For more information on themes and colors see the official [CustomTkinter documentation](https://github.com/TomSchimansky/CustomTkinter/wiki/Themes).

# Custom Computation Configurations

To add a custom computation script, you can paste it into a new folder in ComputationMethods.

Also, create a folder in Model/ComputationConfiguration. Next, create computation configurations based on your added script. Start by adding a network configuration by inheriting from the AbstractNetworkConfiguration class and implement the following methods:

- _get_configuration_name_: name, displayed in the application
- _get_configuration_information_: text displayed in the information window
- \[optional\] _get_node_configuration_class_: reference to your node configuration class
- \[optional\] _get_edge_configuration_class_: reference to your edge configuration class
- \[optional\] _get_flow_configuration_class_: reference to your flow configuration class
- _compute_: used to compute your configuration

You can also add attributes if needed. In that case, you might want to adjust the following methods:

- _make_parameter_dict_
- _update_parameter_dict_: receives a dictionary, containing values to write into the configuration
- _to_serialize_dict_: is used to save the attributes when exporting a network
- _to_constructor_dict_: is used when loading a network to create a dictionary for the constructor

Now create an \_\__init_\_\_.py file. This will allow the tool to automatically detect your script. The following code snippet is an example of the \_\__init_\_\_.py file:

```python
import Model
from .YourNetworkConfiguration import YourNetworkConfiguration as YNC

Model.register_network_configuration(YNC, first_option="Network Calculus", second_option="YNC", third_option="CBS") # those options will be displayed in the drop down section
```

# Custom Widgets

If you want to create stylized Tkinter widgets not supported by CustomTkinter, you can do this by using the CustomWidget class.

This method is meant to simplify the stylization of widgets (in light and dark mode), which are not included in CustomTkinter, focusing on methods for styling purposes only. If you want to make further changes to a widget, you might want to take a look at the CustomTkinter [documentation chapter](https://github.com/TomSchimansky/CustomTkinter/wiki/Create-new-widgets-(Spinbox)) on how to create custom widgets.

The following section explains how to implement a stylized version of the Tkinter Menubar (only a simplified version, take a look at the source code of the CustomMenubar for the full version).

Create a class, inheriting from the tk/ttk widget you want to stylize and CustomWidget.

```python
import tkinter as tk
from View.GUI.CustomWidgets.CustomWidget import CustomWidget

class CustomMenubar(tk.Menu, CustomWidget):
```

Use the **init** method to call the both super methods and add additional attributes if needed.

```python
    def __init__(self, parent):
        self.number_of_entries = 0.
        super().__init__(parent)
        CustomWidget.__init__(self, parent) 
```

Lastly, add the following methods:
```python
    def change_widget_style(self):
        bg = ThemeManager.single_color(ThemeManager.theme["color"]["menubar_bg"], self.appearance_mode)
        fg = ThemeManager.single_color(ThemeManager.theme["color"]["menubar_font"], self.appearance_mode)
        hover_bg = ThemeManager.single_color(ThemeManager.theme["color"]["menubar_hover_bg"], self.appearance_mode)
        hover_fg = ThemeManager.single_color(ThemeManager.theme["color"]["menubar_hover_font"], self.appearance_mode)
        self.configure(background=bg, foreground=fg, activebackground=hover_bg, activeforeground=hover_fg)
        for entry in range(0, self.number_of_entries):
            self.entryconfig(entry, background=bg, foreground=fg, activebackground=hover_bg, activeforeground=hover_fg)

    def destroy(self):
        self.remove_tracker()
        super().destroy() # destroys the tk.Menu widget
```
Use the change_widget_style method to set the style/configure the widget. If you want to set a ttk style, you can simply do this by adding a style attribute to the class and configuring it in this method (see e.g. CustomTreeview for more details). 
See the appearance mode section for more information on how to use the ThemeManager to set colors for light and dark mode.

You have to overwrite the destroy method. This method will be called when the widget is supposed to be removed from the application e.g. when the window is dragged to a different tab. The method remove_tracker stops updates on appearance mode changes. You can extend this method by other commands that should be executed before destruction. 

To use the CustomMenubar just declare it as usual:

```python
app = customtkinter.CTk()
menubar = CustomMenubar(app)

self.menu_file = CustomMenubar(menubar)
menubar.add_cascade(menu=self.menu_file, label='File')

app['menu'] = menubar
app.mainloop()
```

# Custom Window Contents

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

For more information on (un)subscribing subjects, see the Observer Pattern section.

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

# Observer Pattern

The project contains build-in classes to facilitate using the Observer pattern.

Subjects can be created by inheriting from the _Subject_ class, located in Network/Subject.
Use the _subscribe(observer)_ method to append an observer to the list of subscribers. You can remove observer from that list, by calling the _unsubscribe(observer)_ method.
Use the _notify(updated_component)_ method to notify every subscriber by sending a reference to the updated component.

Observers can be created by inheriting from the _Observer_ class, located in View/GUI/Observer. You can use the _oberved_subject_ attribute to get access to the observed subject. Overwrite the _update()_ method to handle updates.

Keep in mind to unsubscribe before destroying windows to avoid errors.