# linux-source下载：

Refer：https://blog.csdn.net/qq_42908042/article/details/97129502

查看代码版本：
`mk@mk-Z10PE-D8:~$ apt-cache search linux-source`

下载对应版本代码：
`mk@mk-Z10PE-D8:~$ sudo apt-get install linux-source-4.15.0`

代码默认目录下解压代码：
`mk@mk-Z10PE-D8:/usr/src/linux-source-4.15.0$ sudo tar -xvf linux-source-4.15.0.tar.bz2 `


# demo ko编写

Refer：https://blog.csdn.net/u012142460/article/details/78879079

代码/Makefile见：

Makfile 解读：https://blog.csdn.net/u012142460/article/details/78839997

insmod demo.ko

lsmod | grep demo




