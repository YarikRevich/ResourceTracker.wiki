## Available providers

* Google Cloud Platform(GCP)
* Amazon Web Services(AWS)
* Azure(AZ)

## Modes

_*ResourceTracker*_ can work both like **daemon** and **direct** application

If you select **daemon** mode, the application will send requests using scheduler set by configuration file.

If you select **direct** mode, the application will use requests set in configuration file, and send them only once, and return response to **stdout**.

In order to understand how to use of these modes go to [syntax](Syntax#modes)

## Report 

_*ResourceTracker*_ records all resonses and then can generate reports. 

Those reports can be sent to a certain email set in configurational file.