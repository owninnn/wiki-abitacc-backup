# tmux | 知识星球

**URL:** https://wiki.abitacc.com/home/athand/tools/tmux

**Path:** home/athand/tools/tmux

---

Commands
ctrl-a ctrl-a 在bash下移动到命令行的起始处

ctrl-a ctrl-o 一个session下所有窗口轮转

ctrl-a c 创建新的窗口
ctrl-a t 切换到下一个窗口
ctrl-a T 切换到上一个窗口

ctrl-a \  垂直分割窗口，分割出一个pane
ctrl-a -  水平分割窗口，分割出一个pane

ctrl + hjkl 在pane之间来回移动
ctrl-a +hjkl
ctrl + \ 左右两个pane来回切换
ctrl + l 最近两个pane来回切换

ctrl-a q 展示pane的数字并选择跳转

ctrl-a + HJKL 调整pane的大小

ctrl-a x 关闭当前的pane

ctrl-a ( 切换到上一个session
ctrl-a ）切换到下一个session
Copy

 

会话管理
tmux new　　创建默认名称的会话（在tmux命令模式使用new命令可实现同样的功能，其他命令同理，后文不再列出tmux终端命令）
tmux new -s mysession　　创建名为mysession的会话
tmux ls　　显示会话列表
tmux a　　连接上一个会话
tmux a -t mysession　　连接指定会话
tmux rename -t s1 s2　　重命名会话s1为s2
tmux kill-session　　关闭上次打开的会话
tmux kill-session -t s1　　关闭会话s1
tmux kill-session -a -t s1　　关闭除s1外的所有会话
tmux kill-server　　关闭所有会话
Copy

 

快捷键
prefix s　　列出会话，可进行切换
prefix $　　重命名会话
prefix d　　分离当前会话
prefix D　　分离指定会话
Copy

 

窗口管理
prefix c　　创建一个新窗口
prefix ,　　重命名当前窗口
prefix w　　列出所有窗口，可进行切换
prefix n　　进入下一个窗口
prefix p　　进入上一个窗口
prefix l　　进入之前操作的窗口
prefix 0~9　　选择编号0~9对应的窗口
prefix . 修改当前窗口索引编号
prefix ' 切换至指定编号（可大于9）的窗口
prefix f　　根据显示的内容搜索窗格
prefix &　　关闭当前窗口
Copy

 

Pane管理
prefix %　　水平方向创建窗格
prefix "　　垂直方向创建窗格
prefix Up|Down|Left|Right　　根据箭头方向切换窗格
prefix q　　显示窗格编号
prefix o　　顺时针切换窗格
prefix }　　与下一个窗格交换位置
prefix {　　与上一个窗格交换位置
prefix x　　关闭当前窗格
prefix space(空格键)　　重新排列当前窗口下的所有窗格
prefix !　　将当前窗格置于新窗口
prefix Ctrl+o　　逆时针旋转当前窗口的窗格
prefix t　　在当前窗格显示时间
prefix z　　放大当前窗格(再次按下将还原)
prefix i　　显示当前窗格信息
其他命令
tmux list-key　　列出所有绑定的键，等同于prefix ?
tmux list-command　　列出所有命令
Copy
FAQ
tmux config部分选项变更
https://gist.github.com/tbutts/6abf7fb5b948c066bf180922fb37adcf
For tmux configs: Merge deprecated/removed -fg, -bg, and -attr options into the -style option
Reference
神器tmux中级技巧
https://zhuanlan.zhihu.com/p/166154045