This is my simple git that I had used to give a demo to others on use of Key git commands - typical things to demo are.

# Basic Git commands
* `git config` 
* `git init` 
* `git add .`
* `git clone` 
* `git diff` 
* `git show <commitNumber> -  to show changes in a commit` 
* `git remote add origin https://github.com/RobAllan27/check_git_creds.git` 
* `git push -u origin master`


# Branching
`git branch` 
`git checkout <<branch>>` 
`git merge <<branch>> // say you are in master` 
`git branch -d <<branch>>`

When you have local branch that does not exist remotely – say cant_pull

`git branch --set-upstream-to=origin/cant_pull cant_pull`

`or git push -u`

# Examples
`git checkout -b develop` 
`git push` 
`git checkout -b feature/implement`

then make changes on the feature branch. 
Then merge the change whilst on the develop branch
git merge feature/implementing-auth

## Release
Create a release branch
Then make change in release branch
The switch back to master and merge in the release branch changes.
`git merge release/1.0`
and same for master
`git merge release/1.0 `

## hotfix
git checkout -b hotfix/1.0.1

Then merge back to master and merge back to develop

Why do this - 
* It scales nicely.
* Makes development easier.

# How to simplify this - git flow
* `git-flow.`
* `git flow version`
* `git flow init – pick the names of features`

Here is a typical flow - the various branches. One can name them as appropriate - but within a team it would be good to follow a practice.

![image](https://github.com/RobAllan27/check_git_creds/assets/16955798/54aa778e-b9c5-47e1-a08b-a21c711cbec2)


## Feature
git flow feature start implment-registration
git flow feature finish implment-registration

## Release
git flow release start 1.1 
git branch -D release/1.0
might have to delete the previous release though.
Asks for a tag at the end.

## Hotfix
git flow hotfix start 1.1.1
git flow hotfix finish 1.1.1

Git does lots of the marshalling for us.

Git tag allows us to go back toa previous version.
git checkout -b some_old_version 1.1

# Conflicts
This will show the files with conflicts in them – and we can choose what to keep.
withe the <<< and >>>>> type syntax

# Stash
Stash changes can be obtained and stored.
git stash hides the changes away
To get them back - git stash pop

If you have lots of them one can use the list command
`git stash`
`Saved working directory and index state WIP on develop: 7c694aa Merged with conflicted branch`

`git stash list`
`stash@{0}: WIP on develop: 7c694aa Merged with conflicted branch`

`git stash pop stash@{0}`
`If we stash then we don’t see those values in the git status`
`git stash show stash@{0}`
`git stash show stash@{0} -p is the verbose version.`

`Git stash drop stash@{0}`

`Git stash push -m “give me a name.”`

`git stash push -m "Added the word really in comments"`
`git stash list`
`stash@{0}: On develop: Added the word really in comments`
`stash@{1}: WIP on develop: 7c694aa Merged with conflicted branch`

# Copying Changes
Cherrypick some changes.

`git cherry-pick 38bb9abfe81b8be48414d59563dc31db86ea1574`

or use the shorter 6 character field.

`git cherry-pick 38bb9a`

# Git aliases
We have a global git confige.g 
* `[user]`
* 	`email = rob.m.allan@gmail.com`
* 	`name = RobAllan27`
* `[core]`
* 	`editor = \"C:/Program Files (x86)/GitExtensions/GitExtensions.exe\" fileeditor`
* `[pull]`
* 	`rebase = false`
* `[fetch]`
* 	`prune = false`
* `[rebase]`
* 	`autoStash = false`
* `[diff]`
* 	`guitool = bc`
* `[difftool "bc"]`
* 	`path = C:/Program Files/Beyond Compare 4/bcomp.exe`
* 	`cmd = \"C:/Program Files/Beyond Compare 4/bcomp.exe\" \"$LOCAL\" \"$REMOTE\"`
* `[merge]`
* 	`guitool = bc`
* `[mergetool "bc"]`
* 	`path = C:/Program Files/Beyond Compare 4/bcomp.exe`
* 	`cmd = \"C:/Program Files/Beyond Compare 4/bcomp.exe\" \"$LOCAL\" \"$REMOTE\" \"$BASE\" \"$MERGED\"`
* `[difftool "sourcetree"]`
* 	`cmd = 'C:/Program Files/Beyond Compare 4/BComp.exe' \"$LOCAL\" \"$REMOTE\"`
* `[mergetool "sourcetree"]`
* 	`cmd = 'C:/Program Files/Beyond Compare 4/BComp.exe' \"$LOCAL\" \"$REMOTE\" \"$BASE\" -o \"$MERGED\"`
* 	`trustExitCode = true`
* `[push]`
* 	`default = current`

We have project config file additionally - this might hold some of the config e,g for git flow .

# git aliaies
we cab also create git aliases - globally or on a project basis. 

# git diff
This shows the specific differences

`git diff
diff --git a/temp1/auth.js b/temp1/auth.js
index 9dc18a5..d29e8ef 100644
--- a/temp1/auth.js
+++ b/temp1/auth.js
@@ -8,7 +8,7 @@ function checkCredentials(username, password) {
     return "Login really wonderfully successful Today!";

   } else {
-    return "Invalid username or password. Please try again.";
+    return "Invalid username or password. Please try again - slightly different";
   }
 }`



