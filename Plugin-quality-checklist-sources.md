The plugin quality checklist will produce outputs that are split into categories:

## General metadata about the plugin and this tool

| Output | Source | Description |
| ------- | ------- | --------- |
| Plugin Name | napari hub API | The python package name of the plugin (not the hub display name). |
| Analysis Status | napari-hub-cli tool | SUCCESS if everything worked as expected, or ERROR_MSG if there is a failure. |
| Repository URL | ? | The link to the source code of the plugin |
| Has explicit version in configuration files | | |
| Plugin version | | |
| CLI Tool Version | | |
| Execution Timestamp | | |
| Supported Platforms | | |
| Supported Python versions | | |
| Number of Installed Depenencies | | |
| Codecov results | | |
| Number of analyzed Python files | | |

## Plugin has an open source license

| Output | Source | Description |
| ------- | ------- | --------- |
| Has LICENSE file | plugin's GitHub repository | `True` if a file named LICENSE exists in the plugin repsitory, `False` otherwise. |
| Is licence OSI approved | | |

## Plugin is installable from PyPI

| Output | Source | Description |
| ------- | ------- | --------- |
| Has explicit Linux/MacOS/Windows support | plugin's GitHub repository | The plugin setup files are parsed for [PyPI classifier](https://pypi.org/classifiers/) setup. If `Operating System: OS Independent` is specified, Linux/MacOS/Windows are all set to `True`. Otherwise, the existing classifiers related to operating systems support are parsed for the words `Linux`, `MacOS`, and `Windows`, then set to `True` if those words are present in a classifier (respectively) |
| Installable on Linux/MacOS/Windows | pip based dependency solver | For each platform this is set as follows: For each Python version that is supported by the plugin, a pip based dependency solver is run to determine which dependencies (and versions) would need to be installed to install this plugin. If no valid solution can be found to this problem (e.g. conflicting dependencies), this is marked as `False`. |
| | | |
| | | |


## Plugin supports the napari bundled app

## Plugin tests are passing have a high coverage rate

## Plugin does not depend on specific PyQT or pyside versions

## Plugin is designed for npe2