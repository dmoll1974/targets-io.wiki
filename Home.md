![](https://github.com/dmoll1974/targets-io/blob/master/public/images/assets/targets-io.gif)

## Summary

**Targets-io** is a dashboard application for organizing, analyzing, benchmarking and reporting of test results of performance tests executed with Gatling Tool, JMeter or LoadRunner. Load related metrics are stored in Graphite together with any other relevant metrics of the application under test, for instance resources usage metrics. Any metric stored in Graphite can be benchmarked between test runs, to provide automated feedback on the performance of an application.

## Organizing test results

**Targets-io** allows you to keep track of test results for all your performance test projects. You can add a [_PRODUCT_](https://github.com/dmoll1974/targets-io/wiki/1.-Product) for each application under test and a [_DASHBOARD_](https://github.com/dmoll1974/targets-io/wiki/2.-Dashboard) for each test type, for instance a stress test, endurance test etc. 

## Continuous performance validation

**Targets-io** can automatically benchmark test results to prevent you from spending a lot of time analyzing your test runs triggered from your continuous integration pipeline. The dashboard does the following benchmarks:

* Requirements: check if the results meet the requirements set for a metric.
* Benchmark to previous test run: check if metric deviations, compared to the last test run, stay within configured allowed deviation. This benchmark will give you immediate feedback on the last commits on your code.
* Benchmark to fixed baseline: check if metric deviations, compared to fixed baseline (for instance your current live version), stay within configured allowed deviation.

The requirements / benchmark thresholds can be set on any of the metrics you have configured in your dashboard. The consolidated test run results are exposed via a REST API and can be used to pass or fail your build in your CI server.

## Reporting

**Targets-io** can automatically generate test reports based on specified templates per product and test type (dashboard). The generated reports contain test run meta data, requirement results and annotated graphs an can be enriched with additional information using mark down. By setting the "product release" property of test runs, test results can be grouped and reported to your stakeholders per release. All reports can be exported to PDF for offline use.

## Metrics templates

**Targets-io** allows you to create dashboards quickly based on templated metrics and variables. This feature can save you a lot of time compared to manually configuring dashboards.
