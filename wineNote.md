# Ubuntu安装wine #

## 添加PPA ##

	sudo add-apt-repository ppa:ubuntu-wine/ppa

## 更新列表 ##

	sudo apt-get update

## 安装Wine ##

	sudo apt-get install wine1.7 winetricks

## 中文显示问题 ##

使用原装库

由于 Wine 的字体渲染仍有缺陷，安装相应的 Windows 原装库可以解决上步无法解决的某些罕见问题

	winetricks gdiplus riched20 riched30


## source ##

- [Wine的中文显示与字体设置](http://linux-wiki.cn/wiki/zh-hans/Wine%E7%9A%84%E4%B8%AD%E6%96%87%E6%98%BE%E7%A4%BA%E4%B8%8E%E5%AD%97%E4%BD%93%E8%AE%BE%E7%BD%AE)