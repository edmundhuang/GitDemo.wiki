### Git 忽略文件设置的三种方法
```
# 以'#'开始的行，被视为注释.                                                                                                                          
# 忽略掉所有文件名是 foo.txt的文件.
foo.txt
# 忽略所有生成的 html文件,
*.html
# foo.html是手工维护的，所以例外.
!foo.html
# 忽略所有.o和 .a文件.
*.[oa]
```
#### 方法一
在仓库目录下新建一个名为.gitignore的文件。因为是点开头，没有文件名，没办法直接在windows目录下直接创建，必须通过右键Git Bash，按照Linux的方式来新建.gitignore文件。在VS Code可以添加"."点开头的文件。这种文件在Windows资源管理器中显示为空白文件名（默认不显示后缀）。
下面这个.gitignore文件是Angular CLI忽略设置。
```
dist/
node_modules/
npm-debug.log*
yarn-error.log*

# IDEs
.idea/
jsconfig.json
.vscode/

# Typings file.
typings/

# Misc
tmp/

# Mac OSX Finder files.
**/.DS_Store
.DS_Store
```
.gitignore文件对其所在的目录及所在目录的全部子目录均有效。通过将.gitignore文件添加到仓库，其他开发者更新该文件到本地仓库，以共享同一套忽略规则。
#### 方法二
通过配置.git/info/exclude文件来忽略文件。这种方式对仓库全局有效，只能对自己本地仓库有作用，其他人没办法通过这种方式来共享忽略规则，除非他人也修改其本地仓库的该文件。
#### 方法三
通过.git/config配置文件的core. Excludesfile选项，指定一个忽略规则文件（完整路径。该方式的作用域是也全局的。
