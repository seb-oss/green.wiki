Visual regression tests are carried out on Browserstack using automated Webdriver IO tests. The current automation setup is not entirely straight forward, so let's go over it.

## The test bed
First of all, the test bed and associated tests and baseline images are kept in a separate repository, at https://github.com/seb-oss/green-testbed. The main rationale behind keeping it in a separate repo is that storing all the baselines adds quite a bit of overhead, and potentially requires a lot of commits to update over time. Another benefit is that the test environment closer resembles real-world usage, since the components are consumed from the actual NPM-packages, just like in a real app. This may allow us to catch distribution-related issues that wouldn't be apparent within the mono repo.

The test bed consists of a Lit app published on Github Pages. Different test scenarios can have separate routes within this app. For example, the basic test scenario that runs a visual check on all of the components is located at https://seb-oss.github.io/green-testbed/all-components

Each scenario page should also have an associated test script in the `specs` folder, which implements all the tests that are run against that page.

## Automation

When a `Version Packages` PR is opened in the main Green repo (ie, when a new version is about to be released), a workflow runs that does two things:
1. First it builds and publishes release candidate packages of all the packages that are about to be released. 
2. Then it pokes the build and deploy workflow on the `green-testbed` repo, in order to deploy a version using the release candidate packages.

When the updated testbed page has been deployed, the workflow which runs the visual tests on Browserstack will kick of automatically.

Currently, there is no automated reporting back of the test results to the `Version Packages` PR, but there is a badge that shows the status of the last run of the workflow. Ideally, it's best to wait for the tests to run, and then check the results manually before merging the Version Packages PR, but there's no checks or anything to prevent merging it with failing visual tests.