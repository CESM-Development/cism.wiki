## One-time setup

git clone git@github.com:CESM-Development/cism.git /path/to/local/clone/of/cism

cd /path/to/local/clone/of/cism

git remote rename origin cesm

Obtain access permissions to the ACME-Climate piscees repository, by contacting Andy Salinger (agsalin AT sandia.gov).

git remote add piscees git@github.com:ACME-Climate/cism-piscees.git

git fetch piscees

## Do the following when you want to make changes to the glimmer-cism external in a CESM checkout:

* mv glimmer-cism glimmer-cism.tagged
* ln -s /path/to/local/clone/of/cism glimmer-cism
* Create a branch in glimmer-cism for your work
    * To branch off of a tag, use: git checkout -b BRANCHNAME TAGNAME
    * Skip this step if you are simply testing the head of the 'develop' branch
* Do work on your branch
* Run CESM tests (may also want to run LIVV, depending on the nature of the changes)

Assuming all tests pass:

* Make a tag in the git repo (tagging this branch)
* Push the branch to the CESM-Development github repo: git push cesm BRANCHNAME
    * If you are simply testing the head of the 'develop' branch, then BRANCHNAME will be 'develop'
* Push the tag to the CESM-Development github repo: git push cesm TAGNAME
* mv glimmer-cism glimmer-cism.git
* Update glc's SVN_EXTERNAL_DIRECTORIES and the externals property to point to the tag you just made
* svn update
* diff -r glimmer-cism glimmer-cism.git    – shouldn't show any substantive diffs (the point is to confirm that the tag you're now pointing to is truly identical to what you did the testing on)
* Make a glc tag

Then back in glimmer-cism.git (skip this if you are simply testing the head of the 'develop' branch):

* git push piscees BRANCHNAME:billsacks/BRANCHNAME
* Issue a pull request for your branch at https://github.com/ACME-Climate/cism-piscees

## Simpler workflow if you're testing an existing glimmer-cism branch

If you're testing an existing, probably-good branch (as opposed to doing iterative development), then a simpler workflow is:

* Push the branch and a tag to the CESM-Development github repo
* Update glc's SVN_EXTERNAL_DIRECTORIES and the externals property to point to the tag you just made
* Run 'svn update' to pull down the new tag into the glimmer-cism directory
* Run CESM tests
* Make a glc tag