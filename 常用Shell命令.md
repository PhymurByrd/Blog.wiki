
### kernel/driver日志
1.启动时Kernel boot option：loglevel=level

2.运行时Runtime: dmesg -n level

（注意：demsg -n level 改变的是console上的loglevel，dmesg命令仍然会打印出所有级别的系统信息。）

3.运行时Runtime: echo $level > /proc/sys/kernel/printk

4.运行时Runtime:写程序使用syslog系统调用（可以man syslog）

### siege多实例并发下载：
rm url.txt; 
for i in `seq 50000 60000`; do 
echo "https://mdgwdev.alipay.net/afts/imgmk/A*Tl5ASZXqG1K7QRBOvPI5YgBkAU51AA?t=fBf_SqX9ifqlK3Rx76oMmAAAAABkdU4AAAAA&bz=testcsps&mk=i,4,80,0,0,50,50,A*ysTlTIJwPFwAAAAAAAAAAABkAU51AQ&tid=201911211149_csp_imgwm_0_0_3_0&zoom=${i}v_300w_sf" >> url.txt; 
done; 
siege -c 100 -i -f url.txt

### 统计文件size：
ls -l /Users/phymur/Pictures/alipay_png/*.png  |  awk '{sum+=$5} END {print "SIZE = ", sum}'

### 针对ffmpeg 吃stdin：
cat temp_list.log | while read line; do xxx done，导致循环內 line不对的。

### 不换行显示进度：
echo -ne "\r $count/$total \c"

### make SHELL='bash -x' 可以看到每一步make

***

### 截取文件指定多行
sed -n '100,200p' filename 

***

### 三位运算符: 相当于a>b?a:b
[ -e bin ] && echo “true” || echo “false”
cd lib && echo "done" || echo "fail"

***

### PIPESTATUS：脚本中有管道 | 时，查看命令的结果使用 $PIPESTATUS

do_configure() { ./configure $FFMPEG_FLAGS \ --extra-cflags="$CFLAGS" \ --extra-ldflags="$LDFLAGS" | tee $PREFIX/configuration.txt [ $PIPESTATUS == 0 ] || exit 1}

***

### dd：切割文件、重组文件

dd bs=1 skip=0 count=3440000 if=input.jpg of=output1.dat dd bs=1 skip=214 count=420 if=input.jpg of=output2.dat 
cat output1.dat output2.dat output3.dat >> output.dat

### paste ：合并两个文件为两列

paste -d "\t" eng.txt chi.txt

### 用awk 合并两个文件的列：

awk 'NR==FNR{a[i]=$0;i++}NR>FNR{print a[j]" "$0;j++}' eng.txt chi.txt

***

### 除法：sh里面做带小数的除法（＋／－／＊同理）

div=100; divded=2000

result=`awk -v x=$div -v y=$divded 'BEGIN{printf "%.2f\n",y/x}'`

### 小数大小比较：

bpp_del=`awk 'BEGIN{printf "%.2f\n",'$bpp'-'$last_bpp'}'`

bc_ret=`echo "$bpp_del > $max_bpp_del" | bc`

if [[ $bc_ret -eq 1 ]]; then

 //here

fi

***

### 带路劲的文件，提取文件名（以下去掉了后缀名）

if [[ $target_file =~ '/' ]]; then

filename=`echo $target_file | awk -F '/' '{print $NF}' | awk -F '.' '{print $1}' `

else

filename=`echo $target_file | awk -F '.' '{print $1}' `

fi

新新：https://www.cnblogs.com/Raymontian/p/7111045.html

filename="/Users/phymur/Pictures/cdn_20180215/xjubfe02ph/66666733/zos/rmsportal/eMrRfyFOwRbSVPwwneNJ.png"

获取绝对路径：dirname $filename

获取文件名：${filename##*/} 或 basename $filename

获取文件后缀：${filename##*.}

获取文件名无后缀：${filename##*/} 再${filename%%.*}

${file#*/}：删掉第一个 / 及其左边的字符串：dir1/dir2/dir3/my.file.txt

${file##*/}：删掉最后一个 / 及其左边的字符串：my.file.txt

${file#*.}：删掉第一个 . 及其左边的字符串：file.txt

${file##*.}：删掉最后一个 . 及其左边的字符串：txt

${file%/*}：删掉最后一个 / 及其右边的字符串：/dir1/dir2/dir3

${file%%/*}：删掉第一个 / 及其右边的字符串：(空值)

${file%.*}：删掉最后一个 . 及其右边的字符串：/dir1/dir2/dir3/my.file

${file%%.*}：删掉第一个 . 及其右边的字符串：/dir1/dir2/dir3/my

***

### 获得脚本文件所在的路劲: LOCAL_PATH="$( cd "$( dirname "$0" )" && pwd )"

### 脚本include：. ${dirname "$0"}/test.sh

***

读取文本某一行：sed -n '4p' log.txt

### 读取文本多行: sed -n '100,200p' log.txt

the_file=mem.txt

line_cnt=`cat $the_file | wc -l`

line_idx=1

while :

do

if [[ $line_idx -gt $line_cnt ]]; then

    break

fi

line=`sed -n $line_idx"p" $the_file`

let "line_idx=line_idx+1"

done

***
