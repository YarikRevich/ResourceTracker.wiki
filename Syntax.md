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
| once      | One time      |

## CLI

There are such commands, which can be used from CLI:

| Command      | Description | Parameters |
| ----------- | ----------- | ----------- |
| **help**     | Shows all available commands       |None |
| **start**      | Starts tracking       | project_name(String, _*optional*_)|
| **stop**      | Stops tracking for a certain project or all ones       |project_name(String, _*optional*_) |
| **status**      | Shows status of a certain project or all ones     |project_name(String, _*optional*_) | 
| **describe**      | Describes certain project or request| project_name(String, _*optional*_), request_tag(String, _*optional*_)|
| **logs**      | Shows logs       | limit(Integer, _*optional_*, default: 5)|
| **validate**      | Validates configurational file |None|

