1. work directory
|add
2. staging area
|commit
3. database

git status -s
M: modified
A: staging area
?? untracked

git diff : all changes made from last commit
git diff --staged (--cached): show what has been staged
git -m : open a editor that you can input the commit messages.
git -a -m "xxx" : automatically stage all the chages made, wouldn't affect untracked files.

git rm  ： delete from both the directory and git repository from staging area.
git rm --cached  : only remove it from staging area, to untracked. wouldn't delete the file

git commit --amend,   run right after one commit, stage new files to the last commit.    sss

git restore -- staged : restore staged files
git restore : restore modified files

