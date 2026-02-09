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

git rm  ： delete file from both the directory and git repository from staging area.
git rm --cached  : only remove it from staging area, to untracked. wouldn't delete the file

git commit --amend,   run right after one commit, git add <file>. add new staged file to the last commit.    sss

git restore -- staged : restore staged files
git restore : restore modified files

$ git config --global alias.last 'log -1 HEAD' 新建查看上一个提交的快捷键。

git log --stat

git log --oneline --decorate: 可查看branch指向的commit

git log -p -2 : 查看最近两次的log

git log <branchname> --oneline --graph: 查看特定branch的log.

git log --oneline --decorate --graph --all

(replace reset with restore)
UNDO PULL:
git reset --hard HEAD~1 # move back to the commit before the pull
git reflog : #find the commit hash before pull
git reset --hard <commit hash>
git revert -m 1 HEAD : # create a new commit that revert the last commit, keep the commit history

UNDO STAGE:
git reset HEAD <file>
git restore --staged <file>

UNDO CHANGED FILES:
git checkout -- <file> 
is a dangerous command.Any local changes you made to that file are gone — Git just replaced that file with, the last staged or committed version. Don’t ever use this command unless you
48 absolutely know that you don’t want those unsaved local changes.


git status #会显示远程仓库的分支
git branch --set-upstream-to=remote_test/branch_test_new #设置远程reference branch

git remote add <shortname> <url>: Adding Remote Repositories


BRANCH:
git branch --move <oldbranch> <newbranch>
git push origin --delete <branch> # 删除远程分支

git branch -vv : 显示所有分支，以及当前本地分支链接的远程分支（if exists）

# Add the remote repository if it doesn't exist
git remote add remote_test https://github.com/username/repository.git

# Push your local branch to the remote repository
git push -u remote_test main
