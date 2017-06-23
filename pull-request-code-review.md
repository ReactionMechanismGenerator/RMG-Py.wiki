# What are pull requests?

* You have completed and tested some code changes
* You are ready to add these changes to the master branch
* You need someone to review your changes

# Goals for pull requests / code review

* Understand code
* Ensure good testing
* Keep code user/developer friendly

# Things to put in pull requests

* What has changed? Try to only have 1 major change per PR.
* Motivation for change (issue numbers)
* How should this change be tested?

# Checklist for code review

* Are methods unittested?
* Does this require documentation changes?
* Are there any commits that don't seem to fit?
* Does the code compile and run?
    * Check [RMG-Py unittests](https://travis-ci.org/ReactionMechanismGenerator/RMG-Py) and [RMG-test](https://travis-ci.org/ReactionMechanismGenerator/RMG-tests)
    * If there are scripts, notebooks or other files modified, test them manually
* Do I understand the code?