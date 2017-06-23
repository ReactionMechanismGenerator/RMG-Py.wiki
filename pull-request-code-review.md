# Goals for pull requests / code review


* Understand code
* ensure good testing
* keep code user/coder friendly


# Things to put in pull requests

* What has changed? (try 1 change per PR)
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