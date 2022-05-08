## Configurational file

_*ResourceTracker*_ uses YAML configurational language to set a configuration

These are examples of configurational files for all available cloud providers:

* [Google Cloud Platform(GCP)](docs/images/gcp.img)
* [Amazon Web Services(AWS)](docs/images/aws.img)
* [Azure(AZ)](docs/images/az.img)


"local" is a declaration, which contains statements, which will be related only for a local machine.

"cloud" is a declaration, which contains statements, which will be related only for a cloud provider resources.

Using cloud provider needs passing credentials specified for each provider. It can be passed as a file(can be exported in the cloud provider's console).

Using cloud provider allows to save copy of logs to bucket, so if local log file is lost, it can be loaded from cloud bucket.

"demon" is a declaration, which contains statements, which will be related only for a demon mode. For example there can be set "repeat_each". It means the ticker for listener to check if stated resources are alive.

## CLI

There are such commands, which can be used from command line:

* **help**: shows all available commands;
* **start _*project_name*_**: starts tracking in a chosen **mode**;
* **describe _*project_name*_ _*request_name(optional)*_**: describes settings from configurational file attached to certain project and request;
* **stop _*project_name*_**: stops tracking for a certain project if such one is run;
* **status _*project_name*_**: shows status of a certain project
