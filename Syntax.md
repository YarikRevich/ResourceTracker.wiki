## Configurational file

_*ResourceTracker*_ uses YAML configurational language to set a configuration

These is an example of configurational file for all available cloud providers:

![Configurational file](https://github.com/YarikRevich/ResourceTracker/blob/master/docs/images/configurationalfile.png)

## CLI

There are such commands, which can be used from command line:

* **help**: shows all available commands;
* **start _*project_name*_**: starts tracking in a chosen **mode**;
* **describe _*project_name*_ _*request_name(optional)*_**: describes settings from configurational file attached to certain project and request;
* **stop _*project_name*_**: stops tracking for a certain project if such one is run;
* **status _*project_name*_**: shows status of a certain project
