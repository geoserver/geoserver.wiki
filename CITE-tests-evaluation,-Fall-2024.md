## Introduction

In the recent weeks we established a growing set of Github actions performing CITE tests against the GeoServer code of the specific pull request.

The process works as follows:

* Build a GeoServer WAR file from the code of the PR, with enough modules to run any CITE test suite
* Build a Docker container around the war file and with the specified data directory (some test require a specific data directory)
* Run a docker-compose that has both a running GeoServer and a Teamengine with the require test suite, run the tests
* Verify and report the results

## How Teamengine runs the tests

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

## How are tests run today

Years ago GeoSolutions was tasked to set up a new way to run CITE tests. Back then, only a few tests could be run using the REST API.
The work determined to use Docker, in particular a fork of the OGC teamengine-docker repository, which focused only on having a Web UI.

In particular, the major difference is that the GeoSolutions fork adds the [CLI interface in the docker image as well](https://github.com/geosolutions-it/teamengine-docker/blob/master/teamengine-beta/src/main/resources/docker/Dockerfile#L21), allowing it to be executed as an alternative to the web one.

The majority of the tests, except for the OGC API Features one, are executed using the above image. 
The main issue is, the image is 4 years old, does not contain the recent some test suites (OGC APIs for example) and has outdated versions of the other suites. Here is a diff simplified to show mostly the suite version differences:

![image](https://github.com/user-attachments/assets/9dfaf5b0-8c31-4a8e-aa41-3859e37d98bc)

## How to move forward

Back when the GeoSolutions teamengine-docker fork was worked on, there was not much of a choice, CLI was the only way to run most suites in an automated way. Currently, REST seems to cover most of our needs, and we could run it from current Teamengine releases, with the exception of WCS 1.0 (and eventually CSW 2.0.2, if we wanted to use it).

In order to do so we'll need:

* A way to interpret and summarize the old test suite-generated XML, to locate errors and determine if the suite was successful or not
* A way to run all suites through the REST API (modifications to run_tests.sh) considering that various suites have multiple inputs with different names (it's a key/value set).


