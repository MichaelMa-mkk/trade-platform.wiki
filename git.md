# Git操作规范(单分支版)

### 第一部分(建立项目)
1. 项目管理者
    * 在本地创建项目, 添加文件, 并初始化提交
        ```shell
        git init
        git add README.md
        git commit -m 'first commit'
        ```
    * 在Git托管平台创建项目(远程仓库, 主仓库)(在Git平台上点击按钮操作)
        - *假定项目名为 `repo`*
        - *假定用户名为 `user`*
        - *假定Git平台URL为 `https://gitee.com/`*
    * 在本地添加远程仓库地址，并推送项目到上面(并通过`-u`参数，将其设置为主分支)
        ```shell
        git remote add origin https://gitee.com/user/repo.git
        git push -u origin master
        ```
    * 项目拥有者将成员(参与者, 需要是Git平台的用户)加入项目
2. 项目参与者
    * *假定参与者用户名为 `partner`*
    * fork项目(在Git平台上点击按钮操作)
    * 克隆项目到本地
        ```shell
        git clone https://gitee.com/partner/repo.git
        ```
    * 添加项目上游仓库
        ```shell
        git remote add upstream https://gitee.com/user/repo.git
        ```
### 第二部分(参与者获取主仓库的更新)
1. 项目管理者
    ```shell
    # 拉取远程更新
    git pull origin master
    ```
2. 团队参与者
    * *如果本地有改动，需要先commit, 或者暂时撤销本地改动*
    * 获取远程更新
        ```shell
        git fetch upstream master
        ```
    * 合并远程更新到本地
        ```shell    
        git merge upstream/master
        ```
### 第三部分(提交本地改动到主仓库)
1. 项目管理者
    提交本地改动，并推送到远程仓库
    ```shell
    git commit -m '注释信息'
    git push origin master
    ```
2. 团队参与者
    * 提交本地改动到自己的远程仓库
        ```shell
        git commit -m '注释信息'
        git push origin master
        ```
    * 合并自己的远程更新到中心(上游)仓库(merge, 在Git平台上点击按钮操作)