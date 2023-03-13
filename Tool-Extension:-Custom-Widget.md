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
See the [appearance mode chapter](Home/Appearance Mode) for more information on how to use the ThemeManager to set colors for light and dark mode.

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
