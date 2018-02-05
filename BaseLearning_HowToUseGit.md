### GIT有什么用处?
1、GIT最重要的功能是代码工作者之间的社交工具，用于多人以上的协作编程。(code)    
1、本身作为笔记本记录自己的思想，学习沉淀知识，git本身有检索功能，以及自带云端存储功能。（wiki）     
2、一些轻量级代码存放工具，方便管理代码的迭代和修改以及分享。 (code)            
3、因为GIHUB本身开源，付费才能隐私，所以对于有些私有数据可以用压缩加密的方式去处理，也可以使用其它GIT工具。    
4、可以用作项目管理与规划。(issues)               
   

## 内容
#### 1） 课程概况
目标：git的基本使用方法  
引用资料： http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000

#### 2) 课程知识点
* git配置：  
   * git config --global user.name "yourname"  
   * git config --global user.email "yourmail"  
作用：工作目录下的.gitconfig的个人信息将被添加或更改.
* project用git初始化（只需在第一次提交git这么做）
   * git init
作用：初始化项目，刚开始初始化项目的时候使用,在执行目录会生成.git文件夹.  
* 添加本地文件受git管理
   * git add file
   * 作用：添加文件到暂存区,文件的此时刻更改记录将记录到暂存区。
* 添加暂存区的文件到版本库
   * git commit -m ""
   * 作用：正式进入版本库被正式记录下来，不同版本的代码可以相互回溯。
* 关联代码和远程服务器代码（只需在第一次提交git这么做）
   * git remote add origin (git地址)
* 提交到远程服务器
   * git push origin master  
   * 作用: 把代码提交到远程的master分支
总结：已经可以提交代码及相关配置文件到git上，该功能最为基础，复杂的功能参看进阶知识点。 
 
#### 3)进阶知识点
* git status(重要) 
  * 作用: 查看文件修改状态
* git branch newbranch(次要)
  * 作用: 创建新的代码分支，用于代码优化。
  * 为什么需要建立新分支，参看: http://kb.cnblogs.com/page/132209/
* git log
* git rm (diir) --chache -n

#### `总结：利用业余时间自我摸索进阶知识点，熟悉使用工具只是时间问题，养成提交代码的习惯。`