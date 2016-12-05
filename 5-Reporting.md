Targets-io can automagically generate reports for your test runs and product releases, to share with your team and/or stakeholders. These reports are based on report templates you create per dashboard and requirements you define for a product.

> Since Graphite is build on a fixed size database, metric data will be deleted at some point in time, based on the retention you have set. If a report is created for a test run in Targets-io, the relevant metric data will be persisted in MongoDb, and will be available until the report is deleted. 

This page describes, based on an example, the typical workflow for creating product release reports and test run summaries in Targets-io.

# Product release report

In our example the product release report consists of results for three different acceptance test types: a stress test, load test and endurance test. For these three tests we have defined a dashboards for our product: LOAD, STRESS and ENDURANCE.

We start by specifying requirements for our product that are linked to these test types. From the product menu, select "PRODUCT REQUIREMENTS"

Click the "+" icon to add requirements. Add a stakeholder and a description for the requirements. Then use the "search" icon to select the dashboard for the test type used to cover the requirement. 

In our example the requirements look like this

![Product requirements](https://github.com/dmoll1974/targets-io/blob/master/wiki/product-requirements.PNG)



