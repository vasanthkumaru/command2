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

9th
PART 1 – OPEN GIT BASH AND ENTER THE EXISTING EXPERIMENT 8 REPOSITORY
➢ Open Git Bash
Open the Windows Start menu, search for Git Bash, and launch it.

➢ Navigate to the Desktop and open the Experiment8 folder created in Experiment 8
cd Desktop
cd Experiment8
➢ Verify that this is the existing Git repository
git status
git branch

Do not create another folder and do not run git init. Continue working in the same local repository used for Experiment 8.
PART 2 – DISPLAY THE EXISTING COMMITS CREATED IN EXPERIMENT 8
➢ Display the existing commit history
git log --oneline
PART 3 – SELECT A COMMIT ID FROM THE EXISTING HISTORY
➢ Copy one commit ID from the output of git log --oneline
git log --oneline
PART 7 – SELECT A SPECIFIC COMMIT ID
➢ Store the selected ID for reference
In the commands below, replace COMMIT_ID with the actual ID copied from your own repository.
git show COMMIT_ID
PART 8 – VIEW ONLY THE COMMIT METADATA
➢ Display one commit's metadata without the full change details
git log -n 1 COMMIT_ID

10th
PART 1 – OPEN GIT BASH AND ENTER THE EXISTING EXPERIMENT 8 REPOSITORY
➢ Open Git Bash
Open the Windows Start menu, search for Git Bash, and launch it.
➢ Navigate to the Desktop and open the existing Experiment8 folder
cd Desktop
cd Experiment8
➢ Verify the repository
git status
git branch
PART 2 – DISPLAY THE EXISTING COMMIT HISTORY
➢ Display all commits in concise format
git log --oneline
➢ Display the complete commit history, including author and date
git log
PART 3 – LIST COMMITS BY A SPECIFIC AUTHOR
➢ List commits made by JohnDoe
git log --author="JohnDoe"
This command displays commits whose author information matches JohnDoe.
➢ Display the matching commits in concise format
git log --oneline --author="JohnDoe"
PART 4 – FILTER COMMITS BY DATE RANGE
➢ Display commits made after January 1, 2023
git log --since="2023-01-01"
➢ Display commits made up to December 31, 2023
git log --until="2023-12-31"
PART 5 – FILTER COMMITS BY AUTHOR AND DATE RANGE
➢ List commits made by JohnDoe between January 1, 2023 and December 31, 2023
git log --author="JohnDoe" --since="2023-01-01" --until="2023-12-31"
➢ Display the same result in concise format
git log --oneline --author="JohnDoe" --since="2023-01-01" --until="2023-12-31"
PART 6 – COUNT COMMITS MADE BY EACH AUTHOR
➢ Display the number of commits made by each author
git shortlog -s -n

11th
PART 1 – OPEN GIT BASH AND ENTER THE EXISTING EXPERIMENT 8 REPOSITORY
➢ Open Git Bash
Open the Windows Start menu, search for Git Bash, and launch it.
➢ Navigate to the Desktop and open the existing Experiment8 folder
cd Desktop
cd Experiment8

➢ Verify the repository
git status
git branch
PART 2 – DISPLAY THE COMPLETE COMMIT HISTORY
➢ Display all commits in the repository
git log
➢ Display the history in concise format
git log --oneline
PART 3 – DISPLAY THE LAST FIVE COMMITS
➢ Display the last five commits in the repository history
git log -n 5
➢ Alternative command using the short option
git log -5
PART 4 – DISPLAY THE LAST FIVE COMMITS IN CONCISE FORMAT
➢ Display the last five commits using one-line output
git log --oneline -5
PART 5 – DISPLAY THE LAST FIVE COMMITS WITH FILE STATISTICS
➢ Display the last five commits along with file-change statistics
git log --stat -5
PART 6– VIEW DETAILS OF THE LATEST COMMIT
➢ Display the details of the latest commit
git show HEAD

12th
PART 1 – OPEN GIT BASH AND ENTER THE EXISTING EXPERIMENT 8 REPOSITORY
➢ Open Git Bash
Open the Windows Start menu, search for Git Bash, and launch it.
➢ Navigate to the Desktop and open the existing Experiment8 folder
cd Desktop
cd Experiment8
➢ Verify the repository status and current branch
git status
git branch
PART 2 – DISPLAY THE EXISTING COMMIT HISTORY
➢ Display the commit history in concise format
git log --oneline
➢ View the details of the selected commit
git show COMMIT_ID
PART 3 – CHECK THE WORKING TREE BEFORE REVERTING
➢ Check the repository status
git status
PART 4 – REVERT A SPECIFIC COMMIT
➢ Revert the selected commit
git revert COMMIT_ID
PART 5 – VERIFY THE REVERT COMMIT
➢ Display the updated commit history
git log --oneline
PART 5 – VERIFY THE REVERT COMMIT
➢ Display the updated commit history
git log --oneline
