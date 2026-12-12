7th
PART 1 – OPEN GIT BASH AND ENTER THE REPOSITORY
➢ Open Git Bash
Open the Windows Start menu, search for Git Bash, and launch it.
➢ Navigate to the Desktop
cd Desktop
➢ Enter your project/repository folder
cd Experiment4
Replace Experiment4 with the actual folder name used in your previous experiments.
➢ Verify the current location and repository files
pwd
ls -a
PART 2 – CHECK REPOSITORY STATUS AND COMMIT HISTORY
➢ Check the working-tree status
git status
Expected result: Git displays the current branch and working-tree status. A clean working tree is recommended before tagging.
➢ View the recent commit history
git log --oneline
Observe the commit IDs and commit messages. Identify the latest commit.
➢ View the latest commit details
git show HEAD
PART 3 – CREATE A LIGHTWEIGHT TAG
➢ Create a lightweight tag named v1.0 for the latest commit
git tag v1.0
This creates a lightweight tag named v1.0 pointing to the current commit (HEAD). A lightweight tag is a simple reference to a commit.
➢ List all local tags
git tag
Expected result: The tag v1.0 should appear in the output.
➢ View the commit history with tag information
git log --oneline --decorate
PART 4 – CREATE AN ANNOTATED TAG
➢ Create an annotated tag named v1.1
git tag -a v1.1 -m "Version 1.1 release"
The -a option creates an annotated tag. The -m option adds a message describing the release.
➢ List the available tags
git tag
➢ Display the details of the annotated tag
git show v1.1
➢ Display the details of the lightweight tag
git show v1.0
Compare the output with the annotated tag. The annotated tag includes tag metadata and a message, while the lightweight tag is a simple reference to a commit.
PART 5 – TAG A SPECIFIC COMMIT
➢ Display the commit history
git log --oneline
Choose a commit from the displayed history and copy its commit ID.
➢ Create a lightweight tag for the selected commit
git tag v2.0 <commit-SHA>
Replace <commit-SHA> with the actual commit ID. Do not type the angle brackets. Use a tag name that does not already exist.
➢ Verify the tag and its associated commit
git show v2.0
PART 6 – FILTER AND DESCRIBE TAGS
➢ List tags beginning with v
git tag -l "v*"
Expected result: All local tags whose names begin with v are displayed.
➢ Identify the nearest reachable tag for the current commit
git describe --tags
Git describes the current commit using the nearest reachable tag. If the current commit itself has a tag, that tag may be displayed directly.
PART 7 – DELETE A LOCAL TAG
➢ Delete the local tag v2.0
git tag -d v2.0
This deletes the tag reference from the local repository. It does not delete the commit or project files.
➢ Verify the tag list
git tag
PART 8 – PUSH TAGS TO GITHUB (OPTIONAL)
Ensure that the local repository is connected to the correct GitHub remote. Use the following commands to publish tags.
➢ Check the configured remote repository
git remote -v
Expected result: The remote repository URL, usually named origin, should be displayed.
➢ Push one specific tag to GitHub
git push origin v1.0
This publishes only the v1.0 tag to the remote repository named origin.
➢ Push all local tags to GitHub (optional)
git push origin --tags

8th
PART 1 – OPEN GIT BASH AND ENTER THE REPOSITORY
➢ Open Git Bash
Open the Windows Start menu, search for Git Bash, and launch it.
➢ Navigate to the Desktop
cd Desktop
➢ Enter the project repository
mkdir Experiment8
cd Experiment8
git init
git branch
     notepad 1.txt
     git add 1.txt
   git commit -m “first commit”
PART 2: CREATE AND SWITCH TO SOURCE-BRANCH

          git branch source-branch
          git checkout source-branch

PART 3 – CREATE THE FIRST COMMIT
	notepad payment.txt"       (add some content)
         git add payment.txt"
	git commit -m “Add payment gateway”

PART 4 – CREATE THE SECOND COMMIT
	notepad payment.txt"         (add some content)
         git add payment.txt"
	git commit -m “Fix payment timeout”

PART 5– CREATE THE THIRD COMMIT
       notepad payment.txt"        (add some content)
       git add payment.txt"
       git commit -m “Add payment validation”




PART 5– CREATE THE FOURTH COMMIT
           notepad payment.txt"        (add some content)
           git add payment.txt"
	  git commit -m “Fix payment error”

PART 6 – VIEW COMMITS IN THE SOURCE BRANCH
➢ Display the commit history
git log –oneline
PART 7– SWITCH TO THE TARGET BRANCH
➢ Switch to master
git switch master
➢ Verify the current branch
git branch
PART  8– CHERRY-PICK A SINGLE COMMIT➢ Apply only the two required commits
git cherry-pick   BCD234
git log --oneline
git cherry-pick   DEF456
➢ Verify the selected commits
git log --oneline
PART 9– CHERRY-PICK A RANGE OF CONSECUTIVE COMMITS
➢ Apply a complete commit range
git cherry-pick ABC123^..DEF456
➢ Verify the new commit history
git log –oneline
PART 10 – COMPARE COMMITS BETWEEN BRANCHES
➢ Compare the current branch with source-branch
git cherry -v source-branch
