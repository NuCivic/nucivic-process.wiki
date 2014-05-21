1. checkout the master branch and git pull to make sure you have the latest updates
2. create a new branch `git checkout -b [branch]`
3. make your edits
4. commit your changes
5. push the changes `git push origin [branch]`
6. go to github repo and create a pull request
7. another developer should review and pull the new code into master and then delete the branch

Go back to the master branch to start work on a new ticket `git co master`

JD: when I continued to create new edits from the working branch, I ended up with a lot of merge conflict errors. It seemed to want to include the previous commits into the new commit...