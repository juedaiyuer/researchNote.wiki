# Window个人主页 #

- [Powershell](https://github.com/juedaiyuer/researchNote/wiki/Powershell)
- [DLL]()
- [window查看端口](https://github.com/juedaiyuer/researchNote/wiki/winport)
- [torrent文件类型下载](https://github.com/juedaiyuer/researchNote/wiki/torrent)

## CMD ##

- [cmd杂记](https://github.com/juedaiyuer/researchNote/wiki/cmdnote)

## surface ##

- [surface进入BIOS设置](https://github.com/juedaiyuer/researchNote/wiki/surfacebios)

## 软件列表 ##

>手里有粮，心中不慌

- Everything 一款文件搜索工具
- [putty](https://github.com/juedaiyuer/researchNote/wiki/putty)
- [Xshell](https://github.com/juedaiyuer/researchNote/wiki/Xshell)
- CPUz 检查硬件
- [xftp](https://github.com/juedaiyuer/researchNote/wiki/xftp)
- [qBittorrent]() 下载工具

## 清理垃圾 ##

    特别模式 清理磁盘
    cleanmgr /sageset:99

创建bat文件，粘贴下面的代码执行

    del /f /s /q %systemdrive%\recycled\*.*
    del /f /s /q %windir%\*.bak
    del /f /s /q %windir%\prefetch\*.*
    rd /s /q %windir%\temp & md %windir%\temp
    del /f /q %userprofile%\cookies\*.*
    del /f /q %userprofile%\recent\*.*
    del /f /s /q "%userprofile%\Local Settings\Temporary Internet Files\*.*"
    del /f /s /q "%userprofile%\Local Settings\Temp\*.*"
    del /f /s /q "%userprofile%\recent\*.*"
