本教程来自于[@Heporis](https://github.com/Heporis)

## 使用旧手机录制直播，并调用硬件编码器压制弹幕

### 开始前注意事项

- 安卓版本大于等于 7
- Termux 和安卓 10 的兼容性和解决办法：[参考链接](https://github.com/termux/termux-packages/wiki/Termux-and-Android-10)
- 某些安卓版本的杀后台问题和解决办法：[参考链接](https://github.com/agnostic-apollo/Android-Docs/blob/master/en/docs/apps/processes/phantom-cached-and-empty-processes.md)

    - 各厂商的系统不同，请自行测试处理。  
    - 在安卓 13 上未遇到杀后台的情况。

### 安装 Termux

1. 在 GitHub 上下载最新版 Termux 并安装：[下载链接](https://github.com/termux/termux-app/releases)
    - 将 Termux 的电池优化设置为不受限制。
2. 打开 Termux，提示安装 bootstrap，确认安装。
3. 获取存储权限：
    ```
    termux-setup-storage
    ```
4. 更换国内源：
    ```
    sed -i 's@^\(deb.*stable main\)$@#\1\ndeb https://mirrors.tuna.tsinghua.edu.cn/termux/apt/termux-main stable main@' $PREFIX/etc/apt/sources.list
    ```
5. 更新软件：
    ```
    apt update && apt upgrade -y
    ```
    - 期间会遇到几次是否覆盖升级的提示，输入 y 并回车。
    - 更新后，sources.list 会被覆盖，重新执行一遍换源。
6. 安装 openssh 和 termux-services：
    ```
    pkg install openssh termux-services -y
    ```
7. 设置密码：`passwd`，然后重启 termux。
8. 设置 sshd 自启动：
    ```
    sv-enable sshd
    ```
9. 查看手机 IP 地址：
    ```
    ifconfig
    ```
    - 可以在 WLAN 中设置静态 IP 来固定 IP 地址。
10. ssh 连接 termux，电脑打开终端或者 cmd：
    ```
    ssh -p 8022 ip
    ```
    - 确保手机和电脑在同一子网。
    - 8022 是默认端口，ip 换成上面查到的手机 IP 地址。
- 现在可以在电脑上敲命令了。

### 安装 biliup

1. 安装以下软件：
    ```
    pkg install binutils libxml2 libxslt git wget getconf python rust ffmpeg -y
    ```
2. pip 更换国内源：
    ```
    pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
    ```
3. clang 18.1.5 不支持 -fopenmp-implicit-rpath，导致部分依赖[编译失败](https://github.com/termux/termux-packages/issues/20039)，临时解决办法：
    ```
    _file="$(find $PREFIX/lib/python3.11 -name "_sysconfigdata*.py")"
    rm -rf $PREFIX/lib/python3.11/__pycache__
    cp $_file "$_file".backup
    sed -i 's|-fno-openmp-implicit-rpath||g' "$_file"
    ```
4. Termux 上编译 pycares 4.4.0 报错([下个版本修复](https://github.com/saghul/pycares/pull/195))，临时解决办法：
    ```
    wget https://files.pythonhosted.org/packages/1b/8f/daf60bbc06f4a3cd1cfb0ab807057151287df6f5c78f2e0d298acc9193ac/pycares-4.4.0.tar.gz
    tar -xf pycares-4.4.0.tar.gz
    sed -i s/'#define HAVE_GETSERVBYPORT_R 1'//g ./pycares-4.4.0/deps/build-config/config_android/ares_config.h
    pip install ./pycares-4.4.0
    ```
5. 安装 biliup 和 quickjs ：
    ```
    pip install biliup quickjs
    ```
    - 需保证 GitHub 的连接速度，否则需要很长时间。
    - quickjs 为录制斗鱼平台必需的js解释器。

### 设置 biliup 自启动（Termux-services）

1. 创建一个自启动服务，命名为 biliup：
    ```
    mkdir -p $PREFIX/var/service/biliup
    ```
2. 在子目录里创建一个 run 脚本：
    ```
    nano $PREFIX/var/service/biliup/run
    ```
   
    - 脚本内容如下：
        ```
        #!/data/data/com.termux/files/usr/bin/sh
        cd ~
        biliup
        ```
3. 赋予脚本可执行权限：
    ```
    chmod +x $PREFIX/var/service/biliup/run
    ```
4. 将刚创建的服务设置为自启动：
    ```
    sv-enable biliup
    ```
   
    - Termux-services 的相关命令：
        ```
        sv-enable <service>    # 将服务设为自启动
        sv-disable <service>   # 取消服务的自启动
        sv down <service>      # 停止服务，并使其在本次 Termux 运行期间失效
        sv up <service>        # 启动服务
        sv status <service>    # 查看服务的运行状态
        ```
5. 自行在 webui 中配置 biliup。

### 分段后处理中的视频压制

- 下面是一个简单的分段后处理中压制弹幕的 python 脚本示例，保存到 Termux 的 ~ 目录，赋予可执行权限。
    - 使用到 [DanmakuFactory](https://github.com/hihkm/DanmakuFactory)，自行下载或编译，复制到脚本同目录，并赋予可执行权限。
    - 弹幕样式设置，请查看 DanmakuFactory 官方文档。
    - 非 Termux 使用，请自行设置合适的 -hwaccel 参数(或者直接使用 auto )和 h264 编码器。
        ```
        ffmpeg -hwaccels                   # 查看硬件加速器
        ffmpeg -codecs | grep h264         # 查看 h264 编解码器(linux)
        ffmpeg -codecs | findstr h264      # 查看 h264 编解码器(windows)
        ```
    - Windows 中建议使用 d3d11va，如果不在乎 cpu 的使用率，可以使用 opencl 或 vulkan 硬件加速，速度会更快一些。
    - 测试骁龙 865 使用脚本中的参数压制 1080p 视频的速度可达 2x。
    - 注意源视频文件的扩展名以防止文件覆盖。
    ```python
    import os
    import sys
    import glob
    import shutil
    import subprocess

    def main():
        # 读取标准输入的内容
        video = sys.stdin.readline().strip()
        xml = sys.stdin.readline().strip()

        mp4 = os.path.splitext(video)[0] + '.mp4'
        # 避免 Windows 中绝对路径的转义问题
        ass = os.path.splitext(os.path.basename(xml))[0] + '.ass'

        # 查找当前文件夹 DanmakuFactory 可执行文件
        danmaku_file = None
        for file in glob.glob(os.path.join(os.getcwd(), 'DanmakuFactory*')):
            if os.path.isfile(file):
                danmaku_file = file
                break

        with open(xml, 'r', encoding='utf-8') as xml_file:
            xml_line_count = sum(1 for _ in xml_file)

        if xml_line_count < 5:
            execute_command(f'ffmpeg -i {video} -c copy -v quiet -y {mp4}')
        else:
            execute_command(f'{danmaku_file} -i {xml} -o {ass} -S 50 -O 230 --ignore-warnings')
            execute_command(f'ffmpeg -hwaccel mediacodec -i {video} -vf ass={ass} -c:v h264_mediacodec -c:a copy -crf 15 -b:v 15M -profile:v high -v quiet -y {mp4}')
            os.remove(ass)

        # 移动文件到备份目录
        backup_dir = os.path.join(os.getcwd(), 'backup')
        os.makedirs(backup_dir, exist_ok=True)  # 确保备份目录存在
        shutil.move(video, backup_dir)
        shutil.move(xml, backup_dir)

    def execute_command(command):
        try:
            subprocess.run(command, shell=True, check=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
        except subprocess.CalledProcessError as e:
            print(f"Error executing command: {e}")
            sys.exit(1)

    if __name__ == "__main__":
        main()
    ```
- bash 脚本示例：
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
        ffmpeg -i "$input_video" -c copy -v quiet -y "$video_name.mp4"
    else
        ./DanmakuFactory -i "$input_XML" -o "$video_name.ass" -S 50 -O 230 --ignore-warnings > /dev/null
        ffmpeg -hwaccel mediacodec -i "$input_video" -vf "ass=$video_name.ass" -c:v h264_mediacodec -c:a copy -crf 15 -b:v 15M -profile:v high -v quiet -y "$video_name.mp4"
        rm "$video_name.ass"
    fi

    # 移动视频文件和 XML 文件到 backup 文件夹
    mkdir -p backup  # 确保 backup 文件夹存在
    mv "$input_video" "backup"
    mv "$input_XML" "backup"
    ```