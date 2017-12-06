# Github个人笔记 #

## 查看github star排行榜 ##

	star:>数字		查看star数的仓库
	location:China	搜索指定地区用户USER


## 精准分享关键代码 ##

比如你有一个文件里的某一行代码写得非常酷炫或者关键，想分享一下。 可以在url后面加上'#L行号'

	url#L行号

	url#L开始行号--L结束行号

## 通过提交的msg自动关闭issues ##

比如有人提交了个issues https://github.com/AlloyTeam/AlloyTouch/issues/6 然后你去主干上改代码，改完之后提交填 msg 的时候，填入：

    fix https://github.com/AlloyTeam/AlloyTouch/issues/6

这个 issues 会自动被关闭。当然不仅仅是 fix 这个关键字。下面这些关键字也可以：

- close
- closes
- closed
- fixes
- fixed
- resolve
- resolves
- resolved

## 关于pdf ##

github上可以显示pdf文档



## 通过HTML方式嵌入Github ##


## gitattributes设置项目语言 ##

创建.gitattributes

    *. html linguist - language = JavaScript


## 查看自己项目的访问数据 ##

Graphs--Traffic


##_includes##

##图片调整##

引入HTML，[]里放的是图片描述文字，这样的图片就会靠在左侧，大小也不由自己决定

	![](img_url)

固定图片显示大小

	<img width="150" height="150" src="img_url"/>

    <img width="150" height="150" alt="图片描述文字" src="img_url"/>

固定图片显示大小且居中

	<div align=center><img width="150" height="150" src="img_url"/></div>

##使用数学公式##

###使用Google Chart的服务器###



##source##

- [Git&GitHub不完全指南](https://segmentfault.com/bookmark/1230000003102652)
