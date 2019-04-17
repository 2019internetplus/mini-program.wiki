# The mini-program wiki
## 程序简介
心理测评、缓解压力的微信小程序
## 程序页面
* 页面导图

![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-mindmap.png?raw=true)

* 各分页图

![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-index.png?raw=true)
## 程序逻辑
## 版本控制
使用Github进行版本同步, 可以实现多人合作开发，大大得压缩了开发时间。这里有一篇关于微信自带的版本控制的[教程](https://static.oschina.net/news/99140/mini-program-gitee)。
值得注意的是在设置->通用，设置的用户名，邮箱要和github的的用户名和邮箱**一致**。在添加远程仓库时，名称应该填写分支名。记得按时拉取仓库，
以免出现错误。

当然我们建议使用git命令行进行代码同步。
```bash
git clone <this-repo-URL> ./mini-program
cd mini-program

#当你想提交代码时
git add .
git commit -m <commit message>
git push origin master

#当你想拉取项目时
git pull
```
你只需要在微信小程序开发软件中，选择导入项目，找到刚刚clone的地址，选择即可。## ### 