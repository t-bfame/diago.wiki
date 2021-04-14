> This page provides descriptions of several commonly used terms in Diago. 


* **Test Template**: The configuration of the test that user wants to perform. A test template consists of one or more jobs.

* **Job**: A single load-test task to be executed. User creates a job by specifying a worker group, frequency, duration, HTTP URL and payload.  

* **Test Instance**: An instance created from a test template, including all the jobs and chaos specified. User can start a test instance and view its result and metrics.

* **Test Schedule**: A test schedule specifies a recurring run schedule of a test template using Cron notation. 

* **Chaos Simulation**: User also has the option of performing chaos simulation when creating a test template. A chaos instance created from the chaos config simulates a disaster scenario which deletes current pods under load. 