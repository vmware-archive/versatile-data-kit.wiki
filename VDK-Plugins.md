
A plugin is a Python module or distribution that enhances or changes the behavior of a Versatile Data Kit.
Through plugins, functionalities like notebook development of jobs, automatic lineage detection, control service CLI commands and more can be added. 

## Install VDK Plugins

VDK comes with a number of plugins that can be installed to change or extend its behavior. 
```bash
pip install <vdk-plugin-name>
```
Once the plugin is installed, vdk automatically finds it and activates it.
Check the plugin documentation for options. Run `vdk config-help` for a list of all configuration settings of all plugins.


You can find a list of plugins that we have already developed in [plugins directory](https://github.com/vmware/versatile-data-kit/tree/main/projects/vdk-plugins).

➡️ See the [plugins documentation](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-plugins/README.md) for more detailed info.