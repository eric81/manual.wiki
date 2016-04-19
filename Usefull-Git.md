1. 从远程的origin仓库的master分支下载到本地并新建一个分支temp  

   `git fetch origin master:temp`

1. 合并某个分支上的单个commit到另一分支

   例如 合并feature分支的commit 62ecb3 到master
   ```
      git checkout master
      git cherry-pick 62ecb3
   ```
1. 合并某个分支上的一系列commits

   例如 合并feature分支的commit 76cada ~ 62ecb3 到master
   ```
      git checkout -bnewbranch 62ecb3
      git rebase --ontomaster 76cada
   ```
