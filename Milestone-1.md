# Milestone 1 Report
### Kunal Kapoor - github.com/kunnapool
### Ivan Denyssevych - github.com/doorstepalligator``
### Shay Van Pelt - github.com/ShayVanPelt
### https://github.com/kunnapool/elliptic

### Introduction

The open source code used in our project is a fast elliptic curve cryptography program written in plain Javascript. Elliptic curve cryptography is an interesting way to do public-key cryptography using the algebraic structure of an elliptic curve. This program is able to calculate this fast and reliably using javascript. We found this project while searching for interesting repositories without CI already setup on Google. This repository was selected because cryptography is something all we are passionate about and we could set it up and have it running quickly. 


### Migration to CI

The migration of this project to CI was a straightforward process. Few changes had to be made to the code itself as it already contained a build script as well as a test suite. We added Prettier, a node module that checks and standardizes code formatting and made some changes to the project’s package.json file to support Prettier. In addition, we modified the Eslint configuration file to update the linting rules to better suit our needs. One of the challenges we encountered was analyzing the repository and figuring out the structure of the program, which took some time to understand. To add to this, our selected project used Grunt - a Javascript task runner [1] for compilation as well as some third party Grunt packages. Figuring out how to use this software was another challenge that we overcame by watching videos and reading the documentation. Afterwards, we set up Github Actions to execute workflows which are covered in more detail in the following section of this report. Branch protection was also set up so that at least one member would have to review and approve merges. To help us better organize continuous integration of this project, we set up Issue Tracking, a Kanban board and Bug Triage. 	




### CI Workflows

Each of the workflows described below is setup to run as a matrix build that runs simultaneously on 3 different Github runners, each running on a separate operating system; these runners are available and provided by Github and are built on the following operating systems: Ubuntu, MacOs, and Windows. This ensures that the code is platform-independent and builds on all major operating systems.

**Build app with Grunt**

This workflow builds the app upon pushing to the repository as well as upon pull request. The motivation behind this workflow is that all commits should be able to compile and execute - i.e, at no point should a commit (push) break the project, even if it’s in a separate branch in a PR. The .yml file for this is displayed in Figure 1.0. The workflow, which is triggered on every push to the branch and upon merging the branch into the master branch, is divided into the following steps:

* Checkout code in dev branch: This step checks out the code from the local branch onto the Github runner.

* Setup node: This step sets up and installs Node.js v16.0.0.

* Install packages: This step runs npm install to download and install all the node packages that the project needs.

* Compile with Grunt: Finally, this step runs Grunt to build the project - the exact command that is run is defined in the project’s Gruntfile.





















**Run Tests and Lint Check**

This workflow executes the test suite along with static code checking upon push to the master branch. The idea behind this workflow is that every piece of code that is merged into the master branch should work and be backwards compatible. Running the tests ensures that the code is working as it should and the Lint job ensures that the code follows standardized formatting styles. The .yml file for this is displayed in Figure 1.1.

Both these tests use matrix strategy to run on different operating systems, as in the workflow described above. In addition, both the tests begin by checking out the code and installing the required node modules. This workflow is divided into two jobs:

* Running tests: This part of the workflow builds the codebase and runs tests on it; this job ensures the code being merged isn’t broken and also measures code coverage.

* Lint and Prettier checking: This job runs some Lint and Prettier checks. This job needs the previous job to succeed in order to run - the reason being that if the code is failing tests, it needs to be fixed and the formatting style is insignificant. In addition to using matrix strategy for operating systems, this job also uses matrix strategy to run different checks (Lint and Prettier checks). Since this job only checks code formatting styles, it is allowed to fail and continue on error - this means that failing this job won’t cause the workflow to fail. The developers can still look at the style errors and fix them if necessary.

```
name: Build app with Grunt

on:
  push:
    branches: [master]
  pull_request:
    branches: [master]

jobs:
  build:
    runs-on: ${{ matrix.runEnv }}
    strategy:
      matrix:
        runEnv: [ubuntu-latest, windows-latest, macOS-latest]

    steps:
      - uses: actions/checkout@v2

      - name: Use Node.js 16.0.0
        uses: actions/setup-node@v1
        with:
          node-version: 16.0.0

      - name: Install packages
        run: npm install

      - name: Compile/Transpile JS
        run: ./node_modules/grunt/bin/grunt dist
```







Figure 1.0





```

name: Run Tests and Lint checks

on:
  push:
    branches: [master] # only run the check when the PR is merged

jobs:
  runTests:
    runs-on: ${{ matrix.runEnv }}
    strategy:
      matrix:
        runEnv: [ubuntu-latest, windows-latest, macOS-latest]

    steps:
      - uses: actions/checkout@v2

      - name: Use Node.js 16.0.0
        uses: actions/setup-node@v1
        with:
          node-version: 16.0.0

      - name: Install packages
        run: npm install

      - name: Run Tests
        run: ./node_modules/grunt/bin/grunt coveralls

  lint:
    needs: runTests # if code is failing tests, lint and prettier don't matter
    runs-on: ${{ matrix.runEnv }}
    strategy:
      matrix:
        runEnv: [ubuntu-latest, windows-latest, macOS-latest]
        checks:
          [npx prettier --check ./, ./node_modules/eslint/bin/eslint.js ./]

    steps:
      - uses: actions/checkout@v2

      - name: Use Node.js 16.0.0
        uses: actions/setup-node@v1
        with:
          node-version: 16.0.0

      - name: Install packages
        run: npm install

      - name: Run checks
        continue-on-error: true # these checks only check formatting styles, so allowed to fail
        run: ${{ matrix.checks }}

```

Figure 1.1

### CI Change Scenario
Shown below is an example of the workflows that were triggered after merging a PR. The first workflow builds the app on the three operating systems and makes sure the build passes on all of them. The second workflow runs the tests and code formatting checks on the three operating systems. The formatting checks wait for the tests to finish running before starting. 





![Screenshot 2022-02-25 210327](https://user-images.githubusercontent.com/86858743/155829912-e8485c46-aac9-47be-b42a-ef219bcbae32.png)






![Screenshot 2022-02-25 210422](https://user-images.githubusercontent.com/86858743/155829939-1a6c1816-8d07-428a-9c19-9c50637fe701.png)






REFERENCES  
[1] Grunt: The JS Taskrunner Website
https://gruntjs.com/


[Milestone 1 Report.pdf](https://github.com/kunnapool/elliptic/files/8145938/Milestone.1.Report.pdf)

