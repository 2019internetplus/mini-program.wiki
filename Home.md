# The mini-program wiki
## 程序简介
心理测评、缓解压力的微信小程序。我们提供各种各样缓解情绪，治愈心灵的资源。为用户提供各种旋律的歌单，每个歌单里，都能找到和你共鸣的歌曲。此外大量的电影，在视觉、听觉上的给用户极度放松。千万文字的洗刷，总能漂净伤痛。专业的测评，精准详细地评估用户的心理状况，提供详尽的
分析报告。对症下药，提供合适的缓解方案。在夸夸圈里，大家互相夸赞对方。
## 程序页面
* **页面导图**

![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-mindmap.png?raw=true)

  小程序的主要页面如上图所示。
* **各分页图**
   * **首页**

  ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-index.png?raw=true)
   
   1. 顶部是轮播图，放置广告，测评入口，以及一些会员和付费内容。
   2. 推荐歌单和推荐电影，卡片式设计，各每排三个，共两排。以图片为背景，名称放置在底部。提供各种缓解情绪的歌单和电影。
   3. 轻小说，长度适中，能快速阅读的文章。
  * **夸夸圈**
   
  ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-kuakuaquan.png?raw=true)

  每个人都可以发夸夸圈，点赞，评论。当然我们也会过滤掉一些负面消极的评论。
  * **我**
 
  ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-user.png?raw=true)

   _我_ 分为```我的会员```、```我的测评```、```我的收藏```、```我的消息```、```我的购买```。
      
     1. **我的会员**

   ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-uservip.png?raw=true)

   成为会员，我们提供一些特定的服务，能够准确地为用户解决问题。

     2. **我的测评**

   ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-test.png?raw=true)

   拥有大量题库，精确地评估，专业的分析。
     3. **我的收藏**
   
   ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-collections.png?raw=true)

   收藏你感兴趣的资源，随时可以翻看。

     4. **我的消息**
   
   ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-messages.png?raw=true)

   夸夸圈消息评论随时提醒，更有小秘书每日推送哟。

    5. **我的购买**
   
   ![](https://github.com/2019internetplus/mini-program-res/blob/master/mini-program-ui-purchase.png?raw=true)

   付费的优质内容罗列其中。

## 程序逻辑

版本控制用Github进行版本同步, 可以实现多人合作开发，大大得压缩了开发时间。这里有一篇关于微信自带的版本控制的[教程](https://static.oschina.net/news/99140/mini-program-gitee)。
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
你只需要在微信小程序开发软件中，选择导入项目，找到刚刚clone的地址，选择即可。