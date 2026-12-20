---
title: 更换新域名的永久链接
date: '2009-01-18 00:00:00'
slug: geng-huan-xin-yu-ming-de-yong-jiu-lian-jie
categories:
- 网络
tags:
- jekyll
- 域名
---
本博旧域名使用的永久链接格式是：/archives/%post_id%.html ，更换新域名后把链接更改为： /%year%/%monthnum%/%day%/%postname%/ ，因为前面进行了域名重定向操作，永久链接的格式要保持一致才能避免404。
发现了一个很好的插件，可以很好的解决这个矛盾。 [Permalinks Migration](http://www.deanlee.cn/wordpress/permalinks-migration-plugin/) ，可以很方便得把你的永久链接进行重定向。
![](/assets/images/2009/01/e697a0e6a087e9a2981.png)
只需去后台 Update options 一下就好了。
