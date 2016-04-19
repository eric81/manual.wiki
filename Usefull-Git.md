1. 从远程的origin仓库的master分支下载到本地并新建一个分支temp  

   `git fetch origin master:temp`

1. 合并某个分支上的单个commit到master

   ```
      git checkout master
      git cherry-pick 62ecb3
   ```