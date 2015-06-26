#GIT学习笔记
@(GIT)[GIT]

[TOC]


##Git配置
- Git仓库的配置文件放在.git/config文件中：
```
$ cat .git/config 
[core]
    repositoryformatversion = 0
    filemode = true
    bare = false
    logallrefupdates = true
    ignorecase = true
    precomposeunicode = true
[remote "origin"]
    url = https://github.com/Terry-12313/localpepository.git
    fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
    remote = origin
    merge = refs/heads/master
[alias]
    last = log -1
```
而当前用户的Git配置文件放在用户主目录下的一个隐藏文件`.gitconfig`中：
```
$ cat .gitconfig
[alias]
    co = checkout
    ci = commit
    br = branch
    st = status
[user]
    name = Your Name
    email = your@email.com
```


- 设置用户和邮箱
```
$ git config --global user.name "Terry.an"
$ git config --global user.email "18968083721@163.com"
```
`git config` 的 `--global`是全局配置设置，对本地的所有仓库都有效。
- 设置显示信息颜色
```
$ git config --global color.ui true
```
- 忽略特殊文件，通过在版本库下面创建`.gitignore`文件过滤不需要展示的文件。github已经为我们提供了一份`.gitignore`文件模板，可以通过[.gitignore](https://github.com/github/gitignore)访问.
文件内容类似下面这样：
```
# Python:
*.py[cod]
*.so
*.egg
*.egg-info
dist
build
```
最后`gitignore`也需要提交到git库中，也可以进行版本管理.
- 配置别名，通过`git config --global`创建命令别名，简化操作.
```
$ git config --global alias.st status
```


##Git本地库操作
###创建本地库
``` 
$ mkdir localrepository
$ cd localrepository
$ git init
Initialized empty Git repository in G:/localrepository/.git/
``` 
本地创建仓库后通过`git init`命令进行初始化.
###文件修改和提交
```
$ git add readme.txt
$ git commit -m "wrote a readme.txt file"
[master (root-commit) cb926e7] wrote a readme file
 1 file changed, 2 insertions(+)
 create mode 100644 readme.txt
```
`git`中文件提交到仓库需要两步，`git add` 把文件修改添加到暂存区，`git`中管理的是修改，而不是文件，所以每次修改都需要重新`git add`，否则`commit`的时候不会被提交。`git commit` 是把暂存区的所有内容提交到当前分支。

###仓库文件状态查看
```
$ git status
# On branch master
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#    modified:   readme.txt
#
no changes added to commit (use "git add" and/or "git commit -a")
```
`git status`仓库文件状态查看，以列表形式展现新增的文件和修改过的文件列表

###文件修改内容比较
```
$ git diff readme.txt
diff --git a/readme.txt b/readme.txt
index 46d49bf..9247db6 100644
--- a/readme.txt
+++ b/readme.txt
@@ -1,2 +1,2 @@
-Git is a version control system.
+Git is a distributed version control system.
 Git is free software.
```
`git diff`用来比较修改后文件的具体差异内容，通过`+` 和`-`号体现修改的内容。

###文件修改日志和版本回退
**日志查看**
`git log <filename>` 由近到远显示文件修改日志。
`git log --pretty=oneline` 以行的形式显示log信息。
**版本回退** 
- **通过HEAD切换**
`git` 通过`HEAD`的切换完成版本回退，`HEAD^`表示上个版本，或者通过`HEAD~100`指定之前的第几个版本.
```
$ git reset <filename> --hard HEAD^
HEAD is now at ea34578 add distributed
```
- **通过版本切换**
通过版本的方式，可以向前和向后根据版本任意切换，通过`git reflog` 可以查看历史`git`命令和版本记录。
```
$ git reset <filename> --hard 3628164
HEAD is now at 3628164 append GPL
```
`git reset --hard HEAD` 可不带文件名直接在当前目录下执行，表示整个目录回退到HEAD版本。
###撤销修改
```
$ git checkout -- <filename>
```
通过`git checkout -- <filename>` 将文件修改进行撤销，如果文件修改后已经`git add`则还原到修改后的状态（也可以通过`git reset HEAD file`实现）。如果还未`git add`则还原到修改前的状态。如果已经`git commit`则无法撤销，只能通过版本回退操作。
###删除文件
```
$ git rm test.txt
rm 'test.txt'
$ git commit -m "remove test.txt"
[master d17efd8] remove test.txt
 1 file changed, 1 deletion(-)
 delete mode 100644 test.txt
```
通过`git rm`标记删除文件，`git commit` 提交删除。如果文件时误删除的可通过`	git checkout -- <filename>` 将文件还原。如果文件已经`git rm` 则通过`git reset HEAD file`先从暂存区回滚到工作区，在通过`checkout`命令完成文件回滚。
###清理文件
删除一些没有 `git add` 的文件；
```
$ git clean -df
```
`-n` 显示将要删除的文件和目录， `-f` 删除 文件，`-df` 删除文件和目录
##Git远程库操作
###创建SSH Key
远程库使用`git hub`,与远程库交互使用的是SSH加密，需要在本地先创建SSH key。
- **创建本地SSH Key**
```
$ ssh-keygen -t rsa -C "youremail@example.com"
```
回车后，可以在用户主目录里找到`.ssh`目录，里面有`id_rsa`和`id_rsa.pub`两个文件，这两个就是SSH Key的秘钥对，`id_rsa`是私钥，不能泄露出去，`id_rsa.pub`是公钥。
- **Git Hub配置SSH Key**
登陆GitHub，打开“Account settings”，“SSH Keys”页面：
然后，点“Add SSH Key”，填上任意Title，在Key文本框里粘贴id_rsa.pub文件的内容：
###添加远程仓库
- **与远程库建立连接**
```
git remote add origin https://github.com/Terry-12313/localpepository.git
git push -u origin master
```
首先在github上创建仓库，然后根据github提示通过以上命令与远程库建立连接. 其中`git push`是将本地库内容推送到远程库.
我们第一次推送master分支时，加上了`-u`参数，Git不但会把本地的master分支内容推送的远程新的master分支，还会把本地的master分支和远程的master分支关联起来，在以后的推送或者拉取时就可以简化命令。
- **本地修改内容推送远程库**
```
$ git push origin master
```
本地修改后推送到远程master分支。
###从远程库克隆
```
git clone https://github.com/Terry-12313/localpepository2.git
```
在本地执行`git clone` 将指定的远程库拷贝到本地.
##分支管理
###创建与合并分支
- **分支创建**
创建了`dev`分支，并将`HEAD`切换到`dev`分支。
```
$ git checkout -b dev
Switched to a new branch 'dev'
```
显示分支信息
```
$ git branch
* dev
  master
```
`git branch`命令会列出所有分支，当前分支前面会标一个`*`号。
分支切换
```
$ git checkout master
```
通过`git checkout [branch name]`切换具体分支，如果选择一个tag  则通过以下命令.
```
$ git checkout -b <branch name> <tag name>
```
- **分支合并**
```
$ git merge dev
```
首先切换到master分支，然后通过`git merge dev`命令，将dev分支合并，这里使用的是快速合并模式，将master直接指向了dev分支.
```
$ git branch -d dev
Deleted branch dev (was fec145a).
```
删除dev分支.
- **冲突解决**
当合并分支存在冲突时，无法使用快速分支合并模式，需要手工修改冲突文件后再提交。
```
Git is a distributed version control system.
Git is free software distributed under the GPL.
Git has a mutable index called stage.
Git tracks changes of files.
<<<<<<< HEAD
Creating a new branch is quick & simple.
=======
Creating a new branch is quick AND simple.
>>>>>>> feature1
```
删除冲突内容后重新提交。
```
$ git add readme.txt 
$ git commit -m "conflict fixed"
[master 59bc1cb] conflict fixed
```
通过`git log --graph`查看分支合并情况。
```
$ git log --graph --pretty=oneline --abbrev-commit
*   59bc1cb conflict fixed
|\
| * 75a857c AND simple
* | 400b400 & simple
|/
* fec145a branch test
...
```
显示的关闭`Fast forward`模式。`Fast forward`模式下分支删除后，分支的历史信息无法查看，可以通过显示的`--no-ff`参数显示的关闭，这样合并后再删除分支也可以查看分支的历史信息。
```
$ git merge --no-ff -m "merge with no-ff" dev
Merge made by the 'recursive' strategy.
 readme.txt |    1 +
 1 file changed, 1 insertion(+)
```
###BUG 分支策略
- 修复bug时，我们会通过创建新的bug分支进行修复，然后合并，最后删除；
- 当手头工作没有完成时，先把工作现场`git stash`一下，然后去创建分支修复bug，修复后，再通过`git stash list`查看备份列表，最后通过`git stash pop`，回到工作现场。
###Feature分支策略
当根据新特性新建了分支，但最终该分支的功能又不需要了，这时候再删除分支需要通过以下命令，进行强制删除
```
$ git branch -D feature-vulcan
Deleted branch feature-vulcan (was 756d4af).
```
###多人协作
当你从远程仓库克隆时，实际上Git自动把本地的master分支和远程的master分支对应起来了，并且，远程仓库的默认名称是`origin`。要查看远程库的信息，用`git remote`：
```
$ git remote
origin
```
通过`git remote -v`查看详细信息
```
$ git remote -v
origin  https://github.com/Terry-12313/localpepository.git (fetch)
origin  https://github.com/Terry-12313/localpepository.git (push)
```
将分支内容推送到远程库，推送到主干或其他分支，推送前本地需要切换到对应分支。
```
$ git push origin master
```
**OR**
```
$ git push origin dev
```
推送分支的策略，具体哪些需要推送到远程库依据是否需要多人协作判断。
- `master`分支是主分支，因此要时刻与远程同步；
- `dev`分支是开发分支，团队所有成员都需要在上面工作，所以也需要与远程同步；
- `bug`分支只用于在本地修复bug，就没必要推到远程了，除非老板要看看你每周到底修复了几个bug；
- `feature`分支是否推到远程，取决于你是否和你的小伙伴合作在上面开发。
###抓取分支
通过`git pull`从远程库分支下载代码.
```
$ git pull
remote: Counting objects: 5, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 3 (delta 0)
Unpacking objects: 100% (3/3), done.
From https://github.com/Terry-12313/localpepository
   fc38031..291bea8  dev        -> origin/dev
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream dev origin/<branch>
```
如果出现`There is no tracking information for the current branch.`原因是本地dev分支没有与远程origin/dev建立连接，通过以下命令与远程库建立连接
```
$ git branch --set-upstream dev origin/dev
Branch dev set up to track remote branch dev from origin
```
然后在通过`git pull`更新远程代码。如果存在冲突，则在本地修改解决冲突后再重新`push`
##Tag管理
>Git的标签是版本库的快照，是指向某个commit的指针（跟分支的区别是，标签不能移动），所以，创建和删除标签都是瞬间完成的。
###创建tag
首先切换到需要打标签的分支，通常是master，通过以下命令为该分支创建标签
```
$ git tag v1.0
```
使用`git tag` 查看tag信息
```
$ git tag
v1.0
```
也可以对提交历史中某个特定的提交打标签，方法如下，首先查看历史提交记录
```
$ git log --pretty=oneline --abbrev-commit
6a5819e merged bug fix 101
cc17032 fix bug 101
7825a50 merge with no-ff
6224937 add merge
59bc1cb conflict fixed
400b400 & simple
75a857c AND simple
fec145a branch test
d17efd8 remove test.txt
...
```
对指定一次commit id打标签
```
$ git tag v0.9 6224937
```
创建标签时也可以增加说明
```
$ git tag -a v0.1 -m "version 0.1 released" 3628164
```

还可以通过-s用私钥签名一个标签：
```
$ git tag -s v0.2 -m "signed version 0.2 released" fec145a
```
签名采用PGP签名，因此，必须首先安装gpg（GnuPG），如果没有找到gpg，或者没有gpg密钥对，就会报错：
```
gpg: signing failed: secret key not available
error: gpg failed to sign the data
error: unable to sign the tag
```
如果报错，请参考GnuPG帮助文档配置Key。

通过`git shwo <tagname>`查看标签的详细信息.
```
$ git show v0.9
commit 622493706ab447b6bb37e4e2a2f276a20fed2ab4
Author: Terry an <18968083721@163.com>
Date:   Thu Aug 22 11:22:08 2013 +0800

    add merge
...
```
###Tag操作

如果将标签推送到远程，使用`git push origin <tagname>`
```
$ git push origin v1.0
Total 0 (delta 0), reused 0 (delta 0)
To https://github.com/Terry-12313/localpepository.git
 * [new tag]         v1.0 -> v1.0
```
**OR**
一次性推送所有未上传的标签，通过`git push origin --tags`命令
```
$ git push origin --tags
Counting objects: 1, done.
Writing objects: 100% (1/1), 554 bytes, done.
Total 1 (delta 0), reused 0 (delta 0)
To https://github.com/Terry-12313/localpepository.git
 * [new tag]         v0.2 -> v0.2
 * [new tag]         v0.9 -> v0.9
```

通过`git tag -d <tagname>`删除一个标签
```
$ git tag -d v0.1
Deleted tag 'v0.1' (was e078af9)
```
如果要删除远程的标签，首先通过上面命令删除本地标签，在通过`git push origin :refs/tags/<tagname>`命令删除远程标签。
```
$ git push origin :refs/tags/v0.9
To https://github.com/Terry-12313/localpepository.git
 - [deleted]         v0.9
```
