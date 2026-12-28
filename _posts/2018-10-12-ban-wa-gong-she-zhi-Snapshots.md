---
title: 搬瓦工设置Snapshots
date: '2018-10-12 00:00:00'
slug: ban-wa-gong-she-zhi-Snapshots
categories:
- 网络
tags:
- 网站
- 数据库
- 服务器
---
除了定期备份网站，数据库外，定期备份Snapshots（快照）， 将来万一哪天系统出问题了，恢复Snapshots也能将损失降到最低。

尤其是爱折腾的小伙伴。

搬瓦工后台-Snapshots-create new Snapshots。

![](/assets/images/2018/10/Snapshots-450x288.png)
如图，稍等几分钟就好了。创建过程VPS会重启。快照默认保存30天，可设置永久保存。还可下载，可还原，可导出。

Import a Snapshots， 还可以导入其他Snapshots。
