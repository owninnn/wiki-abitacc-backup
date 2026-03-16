# ARM DS-5 部署说明文档 | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/tools/ARMDS5

**Path:** home/athand/tools/ARMDS5

---

ARM DS-5安装说明

Win10的安装包：https://doc.abitacc.com/share/ZlBmXAST

 

License Management程序安装包：https://doc.abitacc.com/api/public/dl/jRyu1g9t/04-Tools/05-DS5_Tools/License%20Management/BX002-PT-00007-r11p17-02rel0.zip

官网下载地址：https://developer.arm.com/Tools%20and%20Software/License%20Management#Downloads

License server程序启动命令：

cd /usr/local/BX002-PT-00007-r11p17-02rel0
sudo LD_PRELOAD=./hook.so ./lmgrd -c /usr/local/BX002-PT-00007-r11p17-02rel0/license.dat -l /usr/local/BX002-PT-00007-r11p17-02rel0/debug.log
Copy

 

安装步骤：

先解压DS000-BN-00000-r23p1-00rel1.zip
双击运行armds-2023.1.exe，并按照引导完成安装
打开ARM DS， 并进行License授权，使用license.dat文件进行授权
需要先把Win10下的以太网的MAC地址修改为a4bb6d241b12(从license.dat文件里面得到的)
最后将Development Studio Workspace目录复制到C:\Users\wangxinlu\Development Studio Workspace（注意：先把C:\Users\wangxinlu\Development Studio Workspace目录删除，然后再整个目录copy过来）。Development Studio Workspace里面的内容是已经配置好的sdf，因此不需要从头开始配置
打开ARM DS IDE， 修改DB路径为C:\Users\wangxinlu\Development Studio Workspace\ExtensionDB， 并应用保存即可

 

修改configuration database路径：

 

下面图示修改以太网的MAC地址：

 

License授权配置：

 

 

J6 DS使用说明文档里面涉及的工具包和脚本：https://doc.abitacc.com/share/JGSqifbY，其说明安装的是Linux版本的DS5

 

参考资料
ARM DS-5 Getting Started Guide
Nvdia ARM DS-5/DEVELOPMENT STUDIO SETUP
J6 DS使用说明
ARM DS用户手册：debugger_user_guide_100953_0529_00_en.pdf