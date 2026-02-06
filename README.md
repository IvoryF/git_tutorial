1. work directory
|add
2. staging area
|commit
3. database

git config --list --show-origin : show all configs

git status -s
M: modified
A: staging area
?? untracked

git diff : all changes made from last commit
git diff --staged (--cached): show what has been staged
git comit -m : open a editor that you can input the commit messages.
git commit -a -m "xxx" : automatically stage all the chages made, wouldn't affect untracked files.

git rm  ： delete from both the directory and git repository from staging area.
git rm --cached  : only remove it from staging area, to untracked. wouldn't delete the file

git commit --amend,   run right after one commit, stage new files to the last commit.    sss

git restore -- staged : restore staged files
git restore : restore modified files

$ git config --global alias.last 'log -1 HEAD' 新建查看上一个提交的快捷键。

git log --oneline --decorate: 可查看branch指向的commit

git log <branchname> --oneline --graph: 查看特定branch的log.

git log --oneline --decorate --graph --all


undo pull:
git reset --hard HEAD~1 # move back to the commit before the pull
git reflog : #find the commit hash before pull
git reset --hard <commit hash>

git revert -m 1 HEAD : # create a new commit that revert the last commit

git status #会显示远程仓库的分支
git branch --set-upstream-to=remote_test/branch_test_new #设置远程reference branch