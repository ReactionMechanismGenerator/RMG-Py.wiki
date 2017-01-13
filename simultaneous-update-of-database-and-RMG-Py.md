RMG is held in two different repositories: RMG-Py for code and RMG-database for the database. Sometimes an update of one requires a change in the other. The Travis builds, which ensures pull requests don't break functionality, prevent any update that breaks the code. These simultaneous updates can prevent the Travis build from passing, and then the pull requests can't be merged. One way to overcome this problem:

1. make a pull request for both the database and RMG-Py changes.
1. add a commit to RMG-Py: 
    * change the line in `.travis.yml` from `git clone https://github.com/ReactionMechanismGenerator/RMG-Py.git` to `git clone -b <database_branch_name> https://github.com/ReactionMechanismGenerator/RMG-Py.git`
    * change the line in `deploy.sh` from `git commit --allow-empty -m rmgpy-$REV` to `DB_DEPLOY_BRANCH="<database_branch_name>"`
      `git commit --allow-empty -m rmgpydb-$REV-${DB_DEPLOY_BRANCH}`
1. both travis builds should work
1. when merging the code reviewer should remove the last commit (**someone who knows, place description of how here**)
1. once the RMG-Py pull request goes through, the RMG-database travis build should be able to work. You can rerun the travis build by adding a dummy commit (**is there a better way?**). It should be able to be code reviewed and committed now.

