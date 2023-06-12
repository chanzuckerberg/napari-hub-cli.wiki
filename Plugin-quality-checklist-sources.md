The plugin quality checklist will produce outputs that are split into categories:

For platform specific information (e.g. Linux, MacOS, Windows), these are all separate items in the checklist, but they are described together here.

## General metadata about the plugin and this tool

| Output | Source | Description |
| ------- | ------- | --------- |
| Plugin Name | napari hub API | The python package name of the plugin (not the hub display name). |
| Analysis Status | napari-hub-cli tool | SUCCESS if everything worked as expected, or ERROR_MSG if there is a failure. |
| Repository URL | napari hub API | The link to the source code of the plugin. |
| Has explicit version in configuration files | plugin's setup files (`pyproject.toml`, `setup.cfg`, `setup.py`) | `True` if there is a version listed for the plugin in the configuration files, `False` otherwise. |
| Plugin version | plugin's setup files | The version of the plugin checked that the `napari-hub-cli` was run on. |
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
| All deps are wheels for Linux/MacOS/Windows | | |
| Has no deps with C extensions for Linux/MacOS/Windows | | |
| Had no unexpected error during dependency analysis | | |

## Plugin supports the napari bundled app

| Output | Source | Description |
| ------- | ------- | --------- |
| Has no npe2 parsing errors | | |
| Linux/Windows/MacOS bundle support| | |

## Plugin tests are passing have a high coverage rate

| Output | Source | Description |
| ------- | ------- | --------- |
| Github Action Workflows are configured | | |
| Github Action tests are configured | | |
| Github Action codecov is configured | | |
| Tests are passing for main/master branch | | |
| Project has codecov result on main/master branch | | |
| Tests cover more than 80% of the code for the main/master branch | | |

## Plugin does not depend on specific PyQT or pyside versions

| Output | Source | Description |
| ------- | ------- | --------- |
| Has no dependencies to PySide2 or PyQt5 | | |
| Has no code reference to PySide2 or PyQt5 | | |

## Plugin is designed for npe2
