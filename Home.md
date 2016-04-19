# About
This repository is dedicated for the development of [automated tests for the Workflow module](https://www.drupal.org/node/893294). 

## Scope
* We check every `*.routing.yml` file and create a new issue for every route specified in the modules.

# Contributing
## Writing test cases
Before we start developing automated tests, we should create a list of functionalities we are planning to test. We already created two milestones `UI tests` and `Unit Tests`. As the workflow module comes with several child modules, we created labels for every single child module which we can attach to issues.

Every testcase will be recorded as a new issue in this repository's issue queue.

## Developing tests
As soon as our list of testcases is getting complete, one can start writing actual automated tests. Assign the issue you start working on to yourself. Create a fork of this repository and start working in your custom branch. As soon as your work is done, create a PR while referring the issue number. Best practice here is to use the issue number you're working in in your commit message.

# Finalizing 
As soon as we have a good base of automated tests (which complete with a 100% pass score), we will create a single patch and update the issue on drupal.org. Another suggestion might be that one of the maintainers of the workflow module adds this repository as another remote and merge it with the `8.x-1.x` branch on drupal.org.