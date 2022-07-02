## Configurational file

_*ResourceTracker*_ uses **YAML** configurational language to set a configuration.

You can see an example of **YAML** configurational language using [this](https://github.com/YarikRevich/ResourceTracker/blob/master/default/resourcetracker.yaml) link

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

