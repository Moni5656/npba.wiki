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