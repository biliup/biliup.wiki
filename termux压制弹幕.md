本教程来自于[@Heporis](https://github.com/Heporis)

在旧手机上录制直播，并调用硬件编码器压制弹幕

安装之前需要注意：

安卓版本大于等于7

termux和安卓10的兼容性和解决办法：
https://github.com/termux/termux-packages/wiki/Termux-and-Android-10

某些安卓版本的杀后台和解决办法：
https://github.com/agnostic-apollo/Android-Docs/blob/master/en/docs/apps/processes/phantom-cached-and-empty-processes.md
各厂商的系统不一样，请自行测试处理。我在安卓13上没遇到杀后台的情况。

安装termux
在GitHub上下载最新版termux并安装：https://github.com/termux/termux-app/releases
打开termux后可能会提示安装bootstrap，确认安装。
获取存储权限：
termux-setup-storage

更换国内源：
`sed -i 's@^\(deb.*stable main\)$@#\1\ndeb https://mirrors.tuna.tsinghua.edu.cn/termux/apt/termux-main stable main@' $PREFIX/etc/apt/sources.list`

更新软件：
`apt update && apt upgrade -y`

期间会遇到几次是否覆盖升级的提示，输入y并回车
更新后，sources.list会被覆盖，重新执行一遍换源

安装openssh和termux-services，openssh用于在电脑上敲命令，termux-services用于自启动进程：
`pkg install openssh termux-services -y`

设置密码：
passwd
然后重启termux

设置sshd自启动：
`sv-enable sshd`

查看手机IP地址，也可以在WLAN中设置静态IP来固定IP地址：
`ifconfig`

确保手机和电脑在同一子网中，打开电脑的终端或者cmd，ssh连接termux：
`ssh -p 8022 ip`

8022是默认端口，ip换成上面查到的手机IP地址
现在就可以在电脑上敲命令了。
安装完成后，将termux的电池优化设置成不受限制。

安装biliup
首先安装以下软件：
`pkg install binutils libxml2 libxslt git wget getconf python rust ffmpeg -y`

pip更换国内源：
`pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple`

clang 18.1.5不支持-fopenmp-implicit-rpath，导致部分依赖编译失败，解决办法：
```shell
_file="$(find $PREFIX/lib/python3.11 -name "_sysconfigdata*.py")"
rm -rf $PREFIX/lib/python3.11/__pycache__
cp $_file "$_file".backup
sed -i 's|-fno-openmp-implicit-rpath||g' "$_file"
```
pycares4.4.0版本会编译报错(下个版本修复)，解决办法：
```shell
wget https://files.pythonhosted.org/packages/1b/8f/daf60bbc06f4a3cd1cfb0ab807057151287df6f5c78f2e0d298acc9193ac/pycares-4.4.0.tar.gz
tar -xf pycares-4.4.0.tar.gz
sed -i s/'#define HAVE_GETSERVBYPORT_R 1'//g ./pycares-4.4.0/deps/build-config/config_android/ares_config.h
pip install ./pycares-4.4.0
```
接下来安装biliup，由于需要编译stream-gears，要保证GitHub的连接速度，否则需要很长时间
如果录制斗鱼，还需要js解释器，这里一起安装
`pip install biliup quickjs`

设置biliup自启动（termux-services）
首先创建一个自启动服务，命名为biliup：
`mkdir -p $PREFIX/var/service/biliup`
然后在子目录里创建一个run脚本：
`nano $PREFIX/var/service/biliup/run`
脚本内容如下：
```shell
#!/data/data/com.termux/files/usr/bin/sh
cd ~
biliup
然后赋予脚本可执行权限：
chmod +x $PREFIX/var/service/biliup/run
将刚创建的服务设置自启动：
sv-enable biliup
接下来就可以在webui中配置biliup了
termux-services的相关命令：

sv-enable <service>    # 将服务设为自启动
sv-disable <service>   # 取消服务的自启动
sv down <service>      # 停止服务，并使其在本次Termux运行期间失效
sv up <service>        # 启动服务
sv status <service>    # 查看服务的运行状态
```
后处理中的视频压制
通过调用mediacodec使用硬件编码来压制视频（仅测试过高通处理器）
测试骁龙865使用脚本中的压制参数压制1080p视频的速度是2x。
下面是一个压制弹幕的分段后处理python脚本，保存到termux的目录，赋予可执行权限。
使用到DanmakuFactory，Windows下载exe文件后和脚本一起放在biliup启动文件夹中，Linux需要源码编译，并赋予可执行权限。
```python3
import os
import sys
import glob
import shutil

# 读取标准输入的内容
video = sys.stdin.readline().strip() 
xml = sys.stdin.readline().strip() 

mp4 = os.path.splitext(video)[0] + '.mp4'
ass = os.path.splitext(os.path.basename(xml))[0] + '.ass'

# 查找当前文件夹DanmakuFactory 可执行文件
danmaku_path = None
for file in glob.glob(os.path.join(os.getcwd(), 'DanmakuFactory*')):
    if os.path.isfile(file):
        danmaku_path = file
        break

with open(xml, 'r', encoding='utf-8') as xml_file:
    xml_line_count = sum(1 for _ in xml_file)

if xml_line_count < 5:
    os.system(f'ffmpeg -i {video} -bsf:v h264_mp4toannexb -f mpegts -c copy -v quiet -y {mp4}')
else:
    os.system(f'{danmaku_path} -i {xml} -o {ass} -S 50 -O 230 --ignore-warnings')
    os.system(f'ffmpeg -i {video} -bsf:v h264_mp4toannexb -f mpegts -c copy -v quiet - | ffmpeg -hwaccel mediacodec -i - -vf ass={ass} -c:v h264_mediacodec -c:a copy -crf 15 -b:v 15M -profile:v high -v quiet -y {mp4}')

# 移动文件到备份目录
backup_dir = os.path.join(os.getcwd(), 'backup')
os.makedirs(backup_dir, exist_ok=True)  # 确保备份目录存在
shutil.move(video, backup_dir)
shutil.move(xml, backup_dir)
os.remove(ass)
```
注意源视频文件扩展名以防止覆盖，第一个ffmpeg可以防止B站时间戳跳变导致转码失败。
修改弹幕样式，请查看DanmakuFactory的文档，默认使用微软雅黑字体，如果不修改，Linux可能需要安装字体，不然压制出来的都是口(wsl2中)，termux中好像不用安装。
在其它系统中需要修改-hwaccel参数(或者auto)和h264编码器。
可以使用ffmpeg -hwaccels命令查看硬件加速器，`ffmpeg -codecs | grep h264(windows: ffmpeg -codecs | findstr h264)`查看h264编解码器。根据自己的硬件选择硬件加速器和编码器。
Windows中建议使用d3d11va，如果不在乎cpu的使用率，可以使用opencl或vulkan硬件加速，速度会更快一些。多种编码器可用时，可以先手动测试哪种速度快(记得去掉-v quiet)。
注意，Windows系统中ass滤镜中字幕文件最好不要用绝对路径，因为需要转义字符。
或者bash脚本：
```bash
#!/bin/bash

# 从标准输入读取数据
read input_video
read input_XML

# 提取视频文件的文件名（不带扩展名）
filename=$(basename "$input_video")
video_name="${filename%.*}"

# 判断 XML 文件的行数
xml_line_count=$(wc -l < "$input_XML")

if [ "$xml_line_count" -lt 5 ]; then
    ffmpeg -i "$input_video" -bsf:v h264_mp4toannexb -f mpegts -c copy -v quiet -y "$video_name.mp4"
else
    ./DanmakuFactory -i "$input_XML" -o "$video_name.ass" -S 50 -O 230 --ignore-warnings
    ffmpeg -i "$input_video" -bsf:v h264_mp4toannexb -f mpegts -c copy -v quiet - | ffmpeg -hwaccel mediacodec -i - -vf "ass=$video_name.ass" -c:v h264_mediacodec -c:a copy -crf 15 -profile:v high -b:v 15M -v quiet -y "$video_name.mp4"
fi

# 移动视频文件和 XML 文件到 ./backup 文件夹
mkdir -p ./backup  # 确保 backup 文件夹存在
mv "$input_video" "./backup/"
mv "$input_XML" "./backup/"
rm "$video_name.ass"
```