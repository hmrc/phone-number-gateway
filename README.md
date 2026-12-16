phone-number-gateway
--------------------

`phone-number-gateway` service is a `protected` zone microservice used as the entry point to phone insights services for external consumers via the API Platform.

This repository contains all the openapi documentation for the published apis.

This is a `private government` api and, as such, will need to be subscribed to by CIR team. 

There are 2 published APIs:

. `send-code` - to send a verification code to the supplied mobile phone number

. `verify-code` - to verify that the code provided matches the one sent to the provided mobile phone number

### Unit testing
To run the unit tests for the application, use the following command:

```bash
sbt test
```


### Integration testing
To run the integration tests, use the following command:

```bash
sbt it/test
```

### Code coverage

```bash
sbt clean coverage test it/test coverageReport
```



### SBT Updates Plugin
This project uses the sbt-updates plugin to help manage dependency updates.
For more information on how to use the plugin, please refer to the documentation:

https://github.com/hmrc/platui/blob/main/docs/sbt-updates_plugin-usage.md#sbt-updates-plugin

To check all dependencies (libraries and plugins), the easiest way is to use the command below:

```bash
sbt ";dependencyUpdates; reload plugins; dependencyUpdates"
```

Keep in mind that the output will be split into two parts where the first one will have libraries and second plugins.


contact
-------

Our preferred contact method is our public channel in HMRC Digital Slack: `#team-cip-insights-and-reputation`

If you don't have access to Slack, please email us at `cip-insights-and-reputation-g@digital.hmrc.gov.uk`

### License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").
