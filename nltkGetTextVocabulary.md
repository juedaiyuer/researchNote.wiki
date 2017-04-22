# 获取文本语料和词汇资源 #

## 1. 古腾堡语料库 ##

下载管理

	>>> import nltk
	>>> nltk.download()

![nltk/Screenshot%20from%202017-04-22%2011:17:23.png](https://github.com/juedaiyuer/my_images/blob/master/nltk/Screenshot%20from%202017-04-22%2011:17:23.png)

    >>> nltk.corpus.gutenberg.fileids()
    [u'austen-emma.txt', u'austen-persuasion.txt', u'austen-sense.txt', u'bible-kjv.txt', u'blake-poems.txt', u'bryant-stories.txt', u'burgess-busterbrown.txt', u'carroll-alice.txt', u'chesterton-ball.txt', u'chesterton-brown.txt', u'chesterton-thursday.txt', u'edgeworth-parents.txt', u'melville-moby_dick.txt', u'milton-paradise.txt', u'shakespeare-caesar.txt', u'shakespeare-hamlet.txt', u'shakespeare-macbeth.txt', u'whitman-leaves.txt']

    >>> emma = nltk.corpus.gutenberg.words('austen-emma.txt')
    >>> len(emma)
    192427

处理索引

    >>> emma = nltk.Text(nltk.corpus.gutenberg.words('austen-emma.txt'))
    >>> emma.concordance("surprize")

搜索文本concordance(word),该方法接受一个单词字符串，会打印输入单词在文本中出现的上下文，查看单词的上下文可以帮助我们了解单词的词性。   

另外的导入方法

    >>> from nltk.corpus import gutenberg
    >>> gutenberg.fileids()

一段代码

    >>> for fileid in gutenberg.fileids():
    ...     print fileid
    ... 
    austen-emma.txt
    austen-persuasion.txt
    austen-sense.txt
    bible-kjv.txt
    blake-poems.txt
    bryant-stories.txt
    burgess-busterbrown.txt
    carroll-alice.txt
    chesterton-ball.txt
    chesterton-brown.txt
    chesterton-thursday.txt
    edgeworth-parents.txt
    melville-moby_dick.txt
    milton-paradise.txt
    shakespeare-caesar.txt
    shakespeare-hamlet.txt
    shakespeare-macbeth.txt
    whitman-leaves.txt

raw()函数给我们没有进行过任何语言学处理的文件的内容。  

文本中出现的词汇个数,包括词之间的空格  

	len(gutenberg.raw('austen-emma.txt'))

## 2. 网络和聊天文本 ##

**webtext语料库**

## 3. 布朗语料库 ##




## source ##

- 用Python进行自然语言处理(中文).pdf