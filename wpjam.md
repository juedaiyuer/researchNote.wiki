# 七牛云插件 #

首先我们需要了解什么是 CDN 加速，CDN 加速简单的来说，就是把原服务器上数据复制到其他服务器上，用户访问时，那台服务器近访问到的就是那台服务器上的数据。CDN 加速优点是成本低，速度快。适合访问量比较大的网站。而且，如果你的博客所在的主机是限制流量的，一个很好的办法就是把图片还有其他静态文件部署到其他服务器，这样就会减少主机流量消耗了。  

WordPress果酱作品

使用了七牛云的镜像存储

- [七牛云使用](https://github.com/juedaiyuer/researchNote/wiki/qiniuyunuse)

创建一个空间，比如我自己juedaiyuer.

创建完成之后它会为我的这个空间分配一个二级域名juedaiyuer.qiniudn.com.

个人面板-密钥管理


## 使用记录 ##

绑定域名，之后访问网站，显示比较乱（无格式）

等待生成cname的七牛二级域名

生成了七牛的二级域名之后，到域名管理的地方，去解析一个cname就行。

**CNAME配置**

融合CDN-域名管理-配置

进入域名管理中心，复制CNAME

进入自己的 DNS 服务商提供的账号管理中，找到该域名 point.com ，进入该域名解析设置界面。

填写“主机记录”，一般为www或者@（如果是想让不带www的域名访问，要写@）。

## CNAME ##

什么情况下会用到CNAME记录？
答：如果需要将域名指向另一个域名，再由另一个域名提供ip地址，就需要添加CNAME记录。最常用到CNAME的情况包括：CDN、OSS、WAF、高防IP域名。相同主机记录，可以添加多条CNAME域名，DNS查询时，轮询响应不同CNAME域名。


## source ##

- [我是如何让几乎全中国的 WordPress 用户都使用了七牛的云存储服务 我爱水煮鱼](http://blog.wpjam.com/article/wordpress-users-like-qiniu/)
- [轻松给你的WordPress加速——七牛云存储](https://www.isharebest.com/qiniu.htm)
- [将WordPress部署到七牛云存储实现CDN加速 崔庆才](http://cuiqingcai.com/357.html)
