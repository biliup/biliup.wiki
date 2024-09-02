### 注意事项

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

### 设置 biliup 自启动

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

### 在分段后处理中压制弹幕
参见[弹幕压制](https://github.com/biliup/biliup/wiki/%E5%BC%B9%E5%B9%95%E5%8E%8B%E5%88%B6)
### 安卓系统休眠问题
* 安卓系统会在锁屏并且无网络活动后一段时间进入休眠，AP处理器关闭，导致无法执行部分任务。

  具体表现为：

  主播下播后(网络活动停止)，系统会进入休眠，未完成的分段后处理任务需要非常久才执行完毕；

  如果设置了上传延迟，实际的延迟远大于设置的延迟。
* 启用 Termux 的 wakelock 阻止系统进入休眠。
  * 不在乎电量可以一直开启。
  * 在脚本中加入 wakelock 开关命令节省电量。

    上述弹幕压制脚本内置 wakelock 启用关闭命令。

    添加下载后处理脚本，防止上传延迟过程中系统休眠。

    ```
    #!/bin/bash
    
    termux-wake-lock
    sleep 290 # 略小于上传延迟
    termux-wake-unlock
    
    ```