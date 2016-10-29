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

# How to Build and Test 

Building and Testing on the UW CSE Linux VM
===========================================

Setting up the UW CSE Linux VM
------------------------------
1. Follow the instructions for installing  the VMWare player (Windows/Linux) or Fusion (OSX)at the url: `https://www.cs.washington.edu/lab/software/homeVMs/`
2. The VMWare player can be found at: `http://www.vmware.com/products/player/playerpro-evaluation.html`
3. Donwload and install the "Most Recent Linux VM" by following the instructions at the url: `https://www.cs.washington.edu/lab/software/homeVMs/linuxVM/`
4. Increase the available RAM to the UW CSE Linux VM image from 1 GB to at least 4 GB.

Installing the Android SDK in the VM
------------------------------------
1. In the VM, download the Android command line tools for Linux from the url: `https://developer.android.com/studio/index.html#downloads`
2. Unzip the tools at a location of your choice by copying the zipped files to the chosen parent directory and running the command: `tar xvf [ZIPPED_FILENAME]`, make note of the path to the unzipped directory called `android-sdk-linux`.
3. From the directory `android-sdk-linux/tools` run the command `android` to start up the Android SDK package manager. 
4. Select the following packages: From 'Tools' - Android SDK Tools, Android SDK Platform-tools, Android SDK Build-tools (for all revisions starting with 24); From 'Android 7.0 (API 24)' - SDK Platform, ARM EABIv7a System Image; From 'Extras' - Android Support Repository]
5. Click 'Install packages', accept all liscences and click 'Install', allow several minutes for the process to complete.

Building and Running the Android App
------------------------------------
1. Build the app by executing `build.sh [PATH_TO_ANDROID_SDK]`, for example: `build.sh /home/nbissiri/android-sdk-linux` the result is a file called `app-debug` in `app/build/outputs/apk`
2. Run the Android emulator by executing `run_emulator.sh [PATH_TO_ANDROID_SDK]`
3. Install the app onto the emulator by executing `install_apk.sh [PATH_TO_ANDROID_SDK]`

Running Android Tests
---------------------
1. Run the Android emulator by executing `run_emulator.sh [PATH_TO_ANDROID_SDK]`
2. Run `run_tests.sh [PATH_TO_ANDROID_SDK]`, this will test building, connecting to the emulator, and will run our unit tests.

Installing Dependencies for Ruby
--------------------------------
Install the necessary software by executing `install_ruby.sh` in the `api` repository

Before Running or Testing with Ruby
-----------------------------------
Tell rvm to use version 2.2.4 of Ruby by running `rvm use 2.2.4`

Building and Running the API
----------------------------
Ruby scripts are converted into binary files at runtime, so no build step is necessary, run the Rails server by executing the command `rails server` from within the repository's top level directory.

Testing the API and onebusaway Libraries
----------------------------------------
To run either test suite, execute the command `rake` from the corresponding repositories.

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