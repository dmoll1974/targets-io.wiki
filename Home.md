![](https://github.com/dmoll1974/targets-io/blob/master/public/images/assets/targets-io.gif)

## Summary

**Targets-io** is a dashboard application for organizing, analyzing, benchmarking and reporting of test results of performance tests executed with Gatling Tool, JMeter or LoadRunner. Load related metrics are stored in Graphite together with any other relevant metrics of the application under test, for instance resources usage metrics. Any metric stored in Graphite can be benchmarked between test runs, to provide automated feedback on the performance of an application.

## Organizing test results

**Targets-io** allows you to keep track of test results for all your performance test projects. You can add a _PRODUCT_ for each application under test and a _DASHBOARD_ for each test type, for instance a stress test, endurance test etc. By setting the "product release" property of test runs, test results can be grouped and reported per release.

## Benchmarking

The **Targets-io** dashboard can automatically benchmark test results to prevent you from spending a lot of time analyzing your continuous performance test runs. The dashboard does the following benchmarks:

* Requirements: check if the results meet the requirements set for a metric.
* Benchmark to previous test run: check if metric deviations, compared to the last test run, stay within configured allowed deviation. This benchmark will give you immediate feedback on the last commits on your code.
* Benchmark to fixed baseline: check if metric deviations, compared to fixed baseline (for instance your current live version), stay within configured allowed deviation.

The requirements / benchmark thresholds can be set on any of the metrics you have configured in your dashboard. The consolidated test run results are exposed via a REST API and can be used to pass or fail your build in your CI server.