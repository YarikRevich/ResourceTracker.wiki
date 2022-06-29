## Configurational file

_*ResourceTracker*_ uses YAML configurational language to set a configuration.

These is an example of configurational file for all available cloud providers:

![Configurational file](https://github.com/YarikRevich/ResourceTracker/blob/master/docs/images/configurationalfile.png)

### Scheduler

In order to specify scheduler report frequency there is a specification used for it.

Here is a table with all statements.

| Syntax      | Description |
| ----------- | ----------- |
| 20s     | Each 20 seconds       |
| 20m      | Each 20 minutes       |
| 20h      | Each 20 hours       |
| 20d      | Each 20 days       |
| 20w      | Each 20 weeks       |

## CLI

There are such commands, which can be used from CLI:

| Command      | Description | Parameters |
| ----------- | ----------- | ----------- |
| 20s     | Each 20 seconds       |f |
| 20m      | Each 20 minutes       | f|
| 20h      | Each 20 hours       |f |
| 20d      | Each 20 days       |f | 
| 20w      | Each 20 weeks       | f|

* **help**: shows all available commands;
* **start** _*project_name*_: starts tracking in a chosen **mode**;
* **stop** _*project_name*_: stops tracking for a certain project if such one is run;
* **status** _*project_name*_: shows status of a certain project;
* **describe** _*project_name*_ _*request_name(optional)*_: describes settings from configurational file attached to certain project and request;
* **logs** _*limit(optional;default:5)*_: shows the last logs no longer than stated length
* **validate**: validates configurational file

