# Setup a debugger using VDK

## Visual Studio Code 

1. [Install VDK](install.md#install-sdk)
2. In VSCode go to debug (Ctrl+Shift+D) and go to options (launch.json)
3. Add the following configuration
```
{
    "configurations": [
        {
            "name": "Python: VDK",
            "type": "python",
            "request": "launch",
            "module": "vdk.internal.cli_entry",
            "args": [
                "run",
                "${workspaceFolder}"
            ],
        }
    ]
}
```
4. [Select interpreter](https://code.visualstudio.com/docs/python/environments#_select-and-activate-an-environment) where vdk is installed : 

![](https://code.visualstudio.com/assets/docs/python/environments/select-interpreters-command.png)

## IntelliJ

> :warning: IN PROGRESS (Not done yet)
