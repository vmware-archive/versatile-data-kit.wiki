

Versatile Data Kit SDK (VDK) is the go to tool for developing and running Data Jobs locally. 
It's lego-like extensibility allows for creating different distributions with different plugins installed providing different functionalities. 

But if you are just starting, Quickstart VDK is a good distribution to use for getting started with VDK.

## Prerequisites
Versatile Data Kit CLI requires Python 3.7+. If you're new to Python, we recommend [Anaconda](https://docs.anaconda.com/anaconda/install/index.html).

It's recommended to have the latest version of pip : 
```bash
pip install -U pip setuptools wheel
```

## Installation

[Main README.md guide](https://github.com/vmware/versatile-data-kit/blob/main/README.md#getting-started)

```bash
pip install quickstart-vdk
```
This will install VDK with support for some common databases and job lifecycle management operations.

To upgrade an already existing installation of quickstart-vdk, use: 
```bash
pip install --upgrade --upgrade-strategy eager quickstart-vdk
```

See help to see what you can do:
```bash
vdk --help
```

➡️ Check out [[Getting Started]] to create your first Data Job and the [[Examples]] for the various things you can do with Versatile Data Kit.

