# wordpress插入腾讯视频 #

插入代码，不喜欢插入腾讯视频，专门安装插件，插件越少越好的原则，使用下面的方法。

在文本模式下，在合适的位置插入代码，每次都是替换视频VID以及修改视频显示大小。

    <embed src="http://static.video.qq.com/TPout.swf?auto=1&amp;vid=p0137xar9gt" type="application/x-shockwave-flash" width="460" height="372" align="middle"></embed>

在编辑文章时，选择-文本

<embed src="http://static.video.qq.com/TPout.swf?auto=1&amp;vid=w05061r45t5&amp;amp" type="application/x-shockwave-flash" width="100%" height="100%" align="middle"></embed>

**插入的视频，有广告时间....**

- [尝试揭开Boston Dynamics新发布Atlas后空翻的面纱——其背后的技术浅析](https://www.leiphone.com/news/201711/xkfiTZu08fmd3PPv.html)

上面博文中的腾讯视频就没有广告。

关于它的嵌入视频：

    <embed name="tenvideo_flash_player_1514201106010" width="100%" height="100%" align="middle" id="tenvideo_flash_player_1514201106010" pluginspage="http://get.adobe.com/cn/flashplayer/" src="https://imgcache.qq.com/tencentvideo_v1/player/TPout.swf?max_age=86400&amp;v=20140714" type="application/x-shockwave-flash" allowfullscreen="true" allowscriptaccess="always" bgcolor="#000000" quality="high" flashvars="vid=g0506agnxzt&amp;tpid=0&amp;showend=1&amp;showcfg=1&amp;searchbar=1&amp;pic=//shp.qpic.cn/qqvideo_ori/0/g0506agnxzt_496_280/0&amp;shownext=1&amp;list=2&amp;autoplay=0" wmode="direct">

关于它的资源查看，可以在网页上的腾讯视频上，复制HTML代码。


## 插件wp-video ##
