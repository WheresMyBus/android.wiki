### Table of Contents
1. [How to Obtain](#how-to-obtain)
2. [Project Structure](#project-structure)
3. [How to Build](#how-to-build)
4. [How to Test](#how-to-test)
5. [How to Set Up an Automated Build](#how-to-set-up-an-automated-build)
6. [How to Release](#how-to-release)
7. [Bug Tracking](#bug-tracking)

# How to Obtain

We have three main repositories for our project:
- The [Android](https://github.com/WheresMyBus/android) repository for the front-end part of our app
- The [OneBusAway API Wrapper](https://github.com/WheresMyBus/onebusaway) repository for interacting with the OneBusAway API
- The [Where's My Bus API](https://github.com/WheresMyBus/api) repository for the back-end part of our app

[Back to Top](#table-of-contents)

# Project Structure
The [Android](https://github.com/WheresMyBus/android) repository contains classes for the model portion of our app in the `app/src/main/java/modules` directory. These classes represent the different types of data we will be using and storing. The `app/src/main/java/com/wheresmybus` directory contains the view portion of our app, including classes for our various screens. And classes for our controllers are located in the `app/src/main/java/controllers` directory.

The [OneBusAway API Wrapper](https://github.com/WheresMyBus/onebusaway) repository has two directories with important files, the `lib` directory and the `spec` directory. The `lib` directory contains the various data classes that model the information returned from the OneBusAway API. Additionally, it contains the controller that generates the requests to the OneBusAway API and returns the appropriate data objects based on the information in the response. The `spec` directory contains the tests for the various classes in the `lib` directory.

The [Where's My Bus API](https://github.com/WheresMyBus/api) repository has three directories of note: the `app/models`, `app/controllers`, and `config` directories. The `app/models` folder contains the classes that represent the tables in our database. For example, we will have an alert model with fields that match the columns of the alert table in the database. The `app/controllers` folder contains the classes that will define the various API method calls. Using the example of alerts again, we will create an alerts controller in this folder which will have methods for getting alerts, submitting alerts, deleting alerts, etc. The `config` folder contains various configuration files for things like the database, the web server, and the different environments (development, test, and production).

[Back to Top](#table-of-contents)

# How to Build

...

[Back to Top](#table-of-contents)

# How to Test

We will be using [Travis CI](https://travis-ci.org/) for continuous integration testing of our project. Developers wishing to mimic our tests with Travis should be able to do so by simply using the same `.travis.yml` files found in our project directories and enabling their directory within Travis. This should be as simple as opening an account on travis-ci.org, syncing it with GitHub, and checking the copied directory on your profile.

For testing on local machines, we will be using Android Studio to run tests of our front-end and standard rails commands to test the back-end. Those not using Android Studio should be able to test that part of the application with roughly the same scripts used in the `.travis.yml` file, but that could require them to do some of their own set up that is typically automated by Travis. Ruby tests will use rake, so they can run locally in the same way as on Travis so long as the rakefile remains the same.

[Back to Top](#table-of-contents)

# How to Set Up an Automated Build

The automated daily build and test will be done on Travis using cron jobs. A description of how to set this up can be found [here](https://docs.travis-ci.com/user/cron-jobs/).

[Back to Top](#table-of-contents)

# How to Release

We will use GitHub Releases for releasing new versions of our software. Steps to make a release are [here](https://help.github.com/articles/creating-releases/). GitHub Releases includes adding compiled binaries along with an `.apk` file and documentation. Our releases so far are [here](https://github.com/WheresMyBus/android/releases). We will also include the release in our website and use Travis to test each release with our test client.

[Back to Top](#table-of-contents)

# Bug Tracking

Our list of outstanding and resolved bugs can be found [here](https://github.com/WheresMyBus/android/issues).

[Back to Top](#table-of-contents)