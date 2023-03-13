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