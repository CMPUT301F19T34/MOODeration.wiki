## Finding an issue

Take a look at the list of [issues](https://github.com/CMPUT301F19T34/MOODeration/issues) and find the next thing you would like to work on. High priority issues should be dealt with first and don't work on an issue that someone else is working on.

The most important issues to work on at the moment listed in the half-way checkpoint [milestone](https://github.com/CMPUT301F19T34/MOODeration/milestone/1). This list is not final and may be subject to change.

Once you have chosen an issue, assign it to yourself so that others know you are working on it.

## Creating a new branch

Before making any changes to the code, create a new branch. Give the branch a short descriptive name related to the issue you are working on and append your GitHub username. Example: ```feature/add-mood-rkluzinski```

Make sure that your new branch is checked out before you start making making changes.

It is a good idea to push your changes to this branch to github as you go along. This allows others to see what you are doing, and lets the CI server check your code (once we have that set up).

## Code Style and Testing

Follow the [AOSP Java Code Style Guidelines](https://source.android.com/setup/contribute/code-style) when writing new code. I recommend that everyone takes a quick look at the guidelines before they start programming.

The most important things to include in your code are:
1. Javadoc comments for all non-trivial classes and methods.
2. Unit tests for all code that you implement.
3. Intent tests for all new features.

[Javadoc Reference](https://www.oracle.com/technetwork/java/javase/documentation/index-137868.html)

[JUnit Reference](https://junit.org/junit5/docs/current/user-guide/#writing-tests)

*Intent tests will be covered in a future lab.*

## Before making a pull-request

If the master branch is ahead of your branch, pull and merge the master branch, resolving any merge conflicts. Run all tests and make sure that you do not break any existing functionality.

## Making a pull-request

Once all merge conflicts are resolved, make a push your branch to GitHub and make a pull-request. Notify the team and give them time to look at your changes and make any comments. *Once all comments have been addressed* merge your pull request with master.