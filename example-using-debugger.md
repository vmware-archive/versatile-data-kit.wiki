# Setup a debugger using VDK

## Visual Studio Code 

1. [Install VDK](install.md#install-sdk)
2. In VSCode go to debug (Ctrl+Shift+D) and go to options (launch.json)
3. Add the following configuration
```
{
"name": "Python: VDK",
"type": "python",
"request": "launch",
"program": "",
"args": ["-m", "taurus.vdk.cli_entry", "run", "${workspaceFolder}"],
"console": "externalTerminal"

}
```
4. Open workspace settings ($(pwd)/.vscode/settings.json)
5. Add the following line:
```
"python.pythonPath": "/path_to_vdk_virtual_environment/.../bin/python"
```
6.Happy debugging :smile:

## IntelliJ

> :warning: IN PROGRESS (Not done yet)
