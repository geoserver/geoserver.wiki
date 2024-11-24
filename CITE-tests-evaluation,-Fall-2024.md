# Introduction

In the recent weeks we established a growing set of Github actions performing CITE tests against the GeoServer code of the specific pull request.

The process works as follows:

* Build a GeoServer WAR file from the code of the PR, with enough modules to run any CITE test suite
* Build a Docker container around the war file and with the specified data directory (some test require a specific data directory)
* Run a docker-compose that has both a running GeoServer and a Teamengine with the require test suite, run the tests
* Verify and report the results

# How Teamengine runs the tests

Teamengine is an old project, with multiple ways to write and run the tests.

In terms of test writing:

* Old tests are written using XML/XPath, with Java code executing the test suite. The result normally looks like a text file with the structure of a tree, but also has a corresponding XML representation
* Newer tests written using TestNG, in Java, which can be run also from IDE. The result is a TestNG specific XML file.

In terms of test running, one can check [the user guide](https://opengeospatial.github.io/teamengine/users.html), but in summary:

* Running from a Web UI, interactively. This has to be done in order to get certified. The arguments are provided in a HTML page.
* Running from the command line (CLI, command line interface), with a few shell scripts to execute a test and summarize its results. The arguments are provided in an XML file with the same keys/values as the GUI.
* Running from a REST interface, providing the arguments in a GET request against the suite one wants to run, and receiving back the XML representation of the results (contents depends on how the suite has been written, see above).

Of the above methods, Web and CLI can be run for all suites. The REST interface can be run for most suites, but not all.
The following two screenshots attempt to provide a side-by-side comparison:

![image](https://github.com/user-attachments/assets/6389aad2-df1f-4703-a333-c3d81b4b212c)
![image](https://github.com/user-attachments/assets/e3b30f56-fcd6-4acd-928d-6cc6ef26bbfb)

Among the tests that we might be interested into, the REST API today lacks WCS 1.0 and CSW 2.0.


