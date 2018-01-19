# 防止复制 #

## 代码方法 ##

在主题的footer.php中</body>之前加入下面的代码

    <script type="text/Javascript">
    <!--
    document.oncontextmenu=function(e){return   false;};
    document.onselectstart=function(e){return   false;};
    //-->
    </script>
    <style>
    body{
    -moz-user-select:none;
    }
    </style>
    <SCRIPT LANGUAGE=javascript><!--
    if (top.location != self.location)top.location=self.location;
    // --></SCRIPT>
    <noscript><iframe src=*.html></iframe></noscript>
