Development model: (adding a new feature)

1. Make things work (with minimal functionality)
2. Clean up the code (trying to minimize the amount of code)
3. Add functionality
4. Repeat from step 2 until the feature is done

Each step includes the necessary testing to make sure that the code works. At
least one git commit should be done for each step. Atomic commits are preferred.

If you are not sufficiently familiar with C++, ask other developers to help with
the cleanup phase.

All new features and bigger refactorning that would disturb other development or that may require postponing a release should be done in separate git branches and only merged to master once all problems have been sorted out. The separate branches should also merge master to them quite often to avoid becoming incompatible with the master
branch.

If you are working on master branch, avoid pushing your changes if they break
compiling or any existing functionality. As long as the commits are in your
local repository, they do not disturb other developers. If the development is taking longer, be sure to push your unfinished stuff as a new branch to allow other developers to see what you are working on.
