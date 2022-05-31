通常，我们通过adb操作模拟器，如安装软件、运行shell命令等，但是用windows系统，adb就经常掉线，端口被占用，或者发现不到设备，对于调试或者自动化非常痛苦。就在雷电安装目录下，他们有一个内部使用的ld.exe， 这个执行文件实现了大部分adb命令，而且关键是，保证稳定不断线。废话少说，开始ld.exe 使用教程。（仅支持2.0.44版本以上）
一、找到对应的模拟器
打开cmd
进入模拟器目录：cd /d D:\ChangZhi2\dnplayer2
打开模拟器：
进入ld 程序：ld -s 0
（0 代表第一个模拟器，1 代表第二个模拟器，对应模拟器的index）
第一个模拟器就是0 ，第二个模拟器就是1，依次类推...


除了支持adb这种标准用法，也支持dos输出，获取命令结果。


二、输出在窗口


三、常用Android shell 命令介绍
PM包命令
1）获取模拟器所有包名
ld pm list packages


2）获取模拟器所有包名并且包括APK路径
ld pm list packages -f


3）获取包名对应的APK路径
ld pm path packageName


4）清理应用数据
ld pm clear packageName


5）安装应用
ld pm install path


6）卸载应用
ld pm uninstall packageName

模拟命令
1）模拟输入
ld input text


2）模拟按键
ld input keyevent 键值


3）模拟鼠标点击
ld input tap X Y


4）模拟鼠标滑动
ld input swipe X1 Y1 X2 Y2

属性命令 getprop/setprop
ld setprop phone.imei 865166023949731
ld setprop phone.imsi 460000000000000
ld setprop ro.product.manufacturer iPhone
ld setprop ro.product.model iPhone8
ld setprop phone.linenum 13800000000
ld setprop phone.simserial 89860000000000000000
ld setprop phone.androidid 0123456789abcdef
