# 获取Git仓库
## 在现有目录中初始化仓库
如果你打算使用Git来对现有的项目进行管理，你只需要进入该项目并输入：  
`$ git init`  
该命令将创建一个名为 .git 的子目录，这个子目录含有你初始化的 Git 仓库中所有的必须文件，这些文件是Git 仓库的骨干。 但是，在这个时候，我们仅仅是做了一个初始化的操作，你的项目里的文件还没有被跟踪。  

如果你是在一个已经存在文件的文件夹（而不是空文件夹）中初始化 Git 仓库来进行版本控制的话，你应该开始跟踪这些文件并提交。 你可通过 git add 命令来实现对指定文件的跟踪，然后执行 git commit 提交：  
`$ git add *.c`  
`$ git add LICENSE`  
`$ git commit -m 'initial project version'`  
## 克隆现有的仓库

克隆仓库的命令格式是 git clone [url] 。 比如，要克隆 Git 的可链接库 libgit2，可以用下面的命令：  
`$ git clone https://github.com/libgit2/libgit2`  

如果你想在克隆远程仓库的时候，自定义本地仓库的名字，你可以使用如下命令：  
`$ git clone https://github.com/libgit2/libgit2 mylibgit`  
## 记录每次更新到仓库

编辑过某些文件之后，由于自上次提交后你对它们做了修改，Git 将它们标记为已修改文件。 我们逐步将这些修改过的文件放入暂存区，然后提交所有暂存了的修改，如此反复。所以使用 Git 时文件的生命周期如下：  
![文件的状态变化周期](https://github.com/RubyZwei/C-code/blob/IMG/a.png)  

## 检查当前文件状态
要查看哪些文件处于什么状态，可以用 git status 命令。 如果在克隆仓库后立即使用此命令，会看到类似这样的输出：  
`$ git status`  
`On branch master`  
`nothing to commit, working directory clean`  

现在，让我们在项目下创建一个新的 README 文件。 如果之前并不存在这个文件，使用 git status 命令，你将看到一个新的未跟踪文件：  
`$ echo 'My Project' > README`  
`$ git status`  
在状态报告中可以看到新建的 README 文件出现在 Untracked files 下面。 未跟踪的文件意味着 Git 在之前的快照（提交）中没有这些文件；Git 不会自动将之纳入跟踪范围，除非你明明白白地告诉它“我需要跟踪该文件”， 这样的处理让你不必担心将生成的二进制文件或其它不想被跟踪的文件包含进来。 不过现在的例子中，我们确实想要跟踪管理 README 这个文件。  

## 跟踪新文件
使用命令 git add 开始跟踪一个文件。 所以，要跟踪 README 文件，运行：  
`$ git add README`  
此时再运行 git status 命令，会看到 README 文件已被跟踪，并处于暂存状态：  
只要在 Changes to be committed 这行下面的，就说明是已暂存状态。 如果此时提交，那么该文件此时此刻的版本将被留存在历史记录中。 你可能会想起之前我们使用 git init 后就运行了 git add (files) 命令，开始跟踪当前目录下的文件。 git add 命令使用文件或目录的路径作为参数；如果参数是目录的路径，该命令将递归地跟踪该目录下的所有文件。  

## 暂存已修改文件
`$ git status`  
`$ git add (file)`  
`$ git commit -m (注释)`  

## 状态简览
如果你使用 git status -s 命令或 git status --short 命令，你将得到一种更为紧凑的格式输出。  
`$ git status -s`  
新添加的未跟踪文件前面有 ?? 标记，新添加到暂存区中的文件前面有 A 标记，修改过的文件前面有 M 标记。 你可能注意到了 M 有两个可以出现的位置，出现在右边的 M 表示该文件被修改了但是还没放入暂存区，出现在靠左边的 M 表示该文件被修改了并放入了暂存区。 例如，上面的状态报告显示： README 文件在工作区被修改了但是还没有将修改后的文件放入暂存区,lib/simplegit.rb 文件被修改了并将修改后的文件放入了暂存区。 而Rakefile 在工作区被修改并提交到暂存区后又在工作区中被修改了，所以在暂存区和工作区都有该文件被修改了的记录。

## 忽略文件
