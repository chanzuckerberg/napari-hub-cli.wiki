The plugin metadata checklist is split into parts:

## General metadata about the plugin

| Output                                      | Primary source                                                           | Secondary source | Description                                                                                       |
| ------------------------------------------- | ------------------------------------------------------------------------ | ---------------- | ------------------------------------------------------------------------------------------------- |
| Has explicit version in configuration files | plugin's configuration files (`pyproject.toml`, `setup.cfg`, `setup.py`) | `n/a`            | `True` if there is a version listed for the plugin in the configuration files, `False` otherwise. Versions automatically created from the git/svn information are not considered as being explicit in the plugin's configuration files. |
| Plugin version                              | plugin's configuration files (`pyproject.toml`, `setup.cfg`, `setup.py`) | `n/a`            | The version of the plugin checked that the `napari-hub-cli` was run on.                           |

## Suggested plugin metadata

| Output                | Primary source               | Secondary source                 | Description                                                                                                                                                           |
| --------------------- | ---------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Display Name          | ```npe2 - napari.manifest``` | ```PyPI``` setup                 | `True` if a user facing name of the plugin is specified, either as the `name` key in `PyPI` setup files or `display_name` in their npe2 manifest file.                |
| Summary Sentence      | ```PyPI``` setup             | ```.napari-hub/config.yml```     | `True` if the `summary` key is specified in the `PyPI` setup files or `summary` in the `.napari-hub.config.yml`                                                       |
| Source Code           | ```PyPI``` setup             | ```n/a```                        | `True` if there is a `Source Code` link in the `project_urls` key of the `PyPI` setup files.                                                                          |
| Author Name           | ```PyPI``` setup             | ```.napari-hub/config.yml```     | `True` if the `author` key is specified in the `PyPI` setup files or `authors` in the `.napari-hub.config.yml`                                                        |
| Issue Submission Link | ```PyPI``` setup             | ```n/a```                        | `True` if there is a a `Bug Tracker` link in the `project_urls` key of the `PyPI` setup files.                                                                        |
| Support Channel Link  | ```PyPI``` setup             | ```n/a```                        | `True` if there is a a `User Support` link in the `project_urls` key of the `PyPI` setup files.                                                                       |
| Intro Paragraph       | ```PyPI``` description       | ```.napari-hub/description.md``` | `True` if there is a paragraph of text in between the top level heading and second level heading.                                                                     |
| Screenshot / Video    | ```PyPI``` description       | ```.napari-hub/description.md``` | `True` if there is a screenshot or video (`.mp4, .avi, .mpeg`) or image (`.gif, .png, .jpg, .jpeg, or .svg`) in the description of the plugin that it is not a badge. |
| Usage Overview        | ```PyPI``` description       | ```.napari-hub/description.md``` | `True` if there is a heading with "Usage" or "usage" in it.                                                                                                           |
| Installation          | ```PyPI``` description       | ```.napari-hub/description.md``` | `True` if there is a section in the description of the plugin with `conda install` or `pip install` in it.                                                            |

## Optional metadata

| Output                   | Primary source               | Secondary source | Description                                                                                                                                                                                                                   |
| ------------------------ | ---------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Citation                 | ```CITATION.cff```           | ```n/a```        | `True` if there is a `CITATION.cff` file in the root of the plugin.                                                                                                                                                           |
| Citation Format is Valid | ```CITATION.cff```           | ```n/a```        | `True` if the `CITATION.cff` file is a valid `.cff` file.                                                                                                                                                                     |
| Labels                   | ```.napari-hub/config.yml``` | ```n/a```        | `True` if there is a `labels` key in the `.napari-hub.config.yml` file (see the [Guide to categories](https://github.com/chanzuckerberg/napari-hub/wiki/A-plugin-developer%E2%80%99s-guide-to-categories-on-the-napari-hub)). |
