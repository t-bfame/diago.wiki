> This page assumes you have installed Diago and have a grounding in the basic terminology. Please read up on [how to setup Diago](https://github.com/t-bfame/diago/wiki/Installation) and [core concepts](https://github.com/t-bfame/diago/wiki/Core-Concepts) if you haven't already.

## 1. Visit the Diago UI

Diago should be running in a Kubernetes cluster in the cloud. It serves a web app on port 30007, so open <TODO: insert URL> in your browser. The page you see should look like this:

[[images/home.png]]

The is the home page. It should be empty because you have not run any load tests.

## 2. Create a Test Template

Click on the "Create Test Template" button on the top right corner. You arrive at a page that lets you create a test template. Fill out the form according to the screenshot below (assuming you have a worker group called "test-worker"):

[[images/create-test-template-google.png]]

Click "Submit" when you are done.

## 3. Start a Test Instance

On the home page, use the search bar to search for "Test_GET_Google" and click on the result. This takes you to the test template page.
Click on the "Start Test Instance" button at the top right corner and confirm.

## 4. View Results

While the test instance is running, you can go to the test instance page and view real-time time series data. Just click on the row in the "Executions" table to go to that page.

[[images/test-template-google-processing.png]]

After the test instance is complete, this page will also render aggregated data, such as latency percentiles and status codes.

[[images/test-template-google-done.png]]

## Using the REST API

Alternatively, you can reproduce the above steps using Diago's web endpoints. Please see the [API documentation](https://github.com/t-bfame/diago/wiki/API-Docs). You will need to send requests for creating a test template, starting a test instance, and getting results of a test instance.
