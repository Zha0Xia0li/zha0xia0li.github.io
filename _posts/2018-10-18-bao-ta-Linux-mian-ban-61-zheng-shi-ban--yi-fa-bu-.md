---
title: 宝塔Linux面板 6.1 正式版 已发布！
date: '2018-10-18 00:00:00'
slug: bao-ta-Linux-mian-ban-61-zheng-shi-ban--yi-fa-bu-
categories:
- 资讯
tags:
- 微信
- Python
- 数据库
- Linux
- 服务器
---
[![](/assets/images/2018/10/banner-450x126.png)](/uploads/2018/10/banner.png)
墙裂推荐，非常非常好用的面板。VPS 建站让你从此不再恐惧代码。

更新日志：

1、修正在未绑定宝塔官网帐号的情况下宝塔SSL和绑定微信时未提示绑定宝塔官网帐号的问题
2、修正对Apache2.2的兼容
3、修正Python3环境下的兼容性
4、修正无法清理mysql日志和二进制开关无法使用的问题
5、修正计划任务中的显示问题
6、增加主要环境安装的极速模式
7、优化面板自我恢复机制
8、优化面板缓存器
注意：从5.9升级到6.0的脚本还在测试中，生产环境不要去做升级，当前的安装脚本适合新装使用。

安装脚本：

Centos/Redhat/Fedora:

wget -O install.sh http://download.bt.cn/install/install_6.0.sh && bash install.sh

Debian/Ubuntu:

wget -O install.sh http://download.bt.cn/install/install-ubuntu_6.0.sh && bash install.sh
