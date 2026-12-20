---
title: Jibberbook:基于Ajax在线留言簿
date: '2008-07-06 00:00:00'
slug: Jibberbook-ji-yu-Ajax-zai-xian-liu-yan-bu
categories:
- 网络
tags:
- jekyll
- 网站
- JavaScript
- Linux
- 数据库
---
[Jibberbook](http://jibberbook.com/)是一个开源的构建于PHP5和Javascript，基于Ajax在线留言簿。[Jibberbook](http://jibberbook.com/)的使用也很简单。[留言Demo](http://jibberbook.com/demo/)界面，后台[界面Demo](http://jibberbook.com/demo/admin/)。提供了多种界面，反spam功能，可以将评论内容存储到[MySQL](http://www.mysql.com/)。

安装步骤如下：
1. 解压下载软件.
2. 打开 jibberbook/inc/config.php 在 22行, 将 ‘password’ 改成你想要的密码.
3. 将文件上传到你的网站服务器上.
4. 如果是Linux服务器，请将jibberbook/xml/comments.xml的权限改为777.

演示为：[http://blog.zhaoxiao.li/guestbook/](http://blog.zhaoxiao.li/guestbook/)欢迎留言！
