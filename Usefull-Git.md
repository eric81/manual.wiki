1. 从远程的origin仓库的master分支下载到本地并新建一个分支temp  

   `git fetch origin master:temp`

1. 合并某个分支上的单个commit到master

   ```
      git checkout master
      git cherry-pick 62ecb3
   ```
1. 合并某个分支上的一系列commits

在一些特性情况下，合并单个commit并不够，你需要合并一系列相连的commits。这种情况下就不要选择cherry-pick了，rebase 更适合。还以上例为例，假设你需要合并feature分支的commit76cada ~62ecb3 到master分支。
首先需要基于feature创建一个新的分支，并指明新分支的最后一个commit：`git checkout -bnewbranch 62ecb3`然后，rebase这个新分支的commit到master（--ontomaster）。76cada^ 指明你想从哪个特定的commit开始。`git rebase --ontomaster 76cada^ `得到的结果就是feature分支的commit 76cada ~62ecb3 都被合并到了master分支。
