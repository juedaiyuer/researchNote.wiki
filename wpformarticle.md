# wordpress文章形式 #

wordpress目前支持的文章形式：
日志（aside） - 典型样式就是没有标题。类似于 Facebook 或人人网中更新的一条日志。
相册（gallery） - 图像陈列厅。文章中通常会有“gallery”代码和相应的图像附件。
链接（link） - 链接到其它网站的链接。主题可能会使用文章中的第一个标签作为文章的外部链接。有可能有的文章至包含一个 URL，那么这个 URL 将会被使用；同时，文章标题（post_title）将会是附加到它的锚的名称。
图像（image） - 单张图像。文章中的首个<img/>标记将会被认为是该图片。另外，如果文章只包含一个URL链接，则被认为是该图片的URL地址，而文章标题（post_title）将会作为图片的标题属性。
引语（quote） - 引用他人的一段话。通常使用 blockquote 来包裹引用内容。或者，可能直接将引语写入文章，并将其出处写在标题栏。
状态（status） - 简短更新，通常最多140个字符。类似于微博,Twitter状态消息。
视频（video） - 单一视频。

给主题添加文章形式功能，在主题的functions.php

    add_theme_support( 'post-formats', array( 'aside', 'chat','gallery','image','link', 'quote', 'status', 'video', 'audio' ) );

## source ##

- [浅析WordPress文章形式](http://www.dedewp.com/2506.html)
