# downloads

十二生肖工具的 apt 软件源，支持 Debian 和 Ubuntu，amd64 和 arm64。

目前有一个工具 **rooster-agent**：装在 Linux 机器上，用一条命令看它的 CPU、内存、温度、硬盘健康、流量、容器、系统服务、进程和错误日志。多台机器可以汇总到 rooster server 的网页上看，server 还在测试中，源码不公开。

更多用法见[首页](https://chinese-zodiac-dev.github.io/downloads/)，安装出问题或有建议，到 [Issues](https://github.com/chinese-zodiac-dev/downloads/issues) 反馈。

## 安装和升级

每台机器先添加一次软件源：

```bash
sudo curl -fsSLo /etc/apt/keyrings/zodiac.asc https://chinese-zodiac-dev.github.io/downloads/key.asc
echo "deb [signed-by=/etc/apt/keyrings/zodiac.asc] https://chinese-zodiac-dev.github.io/downloads stable main" | sudo tee /etc/apt/sources.list.d/zodiac.list
```

安装和升级都是这条，装好就在后台运行，开机自动启动：

```bash
sudo apt update && sudo apt install rooster-agent
```

看这台机器的状态：

```bash
rooster-agent status
```

## 卸载

```bash
sudo apt purge rooster-agent
```

设置和本机存的数据会一起删掉，想留着就把 `purge` 换成 `remove`。

软件源也不要了，就一起删掉：

```bash
sudo rm /etc/apt/sources.list.d/zodiac.list /etc/apt/keyrings/zodiac.asc
```

## 使用条款

rooster-agent 可以免费安装和使用，个人和公司都可以。未经许可，不得修改、转售或重新分发安装包。

软件按现状提供，不对使用后果负责。其中的第三方组件按各自的许可授权。

## 维护

`dists`、`pool`、`db` 由 GitHub Actions 自动更新，不要手动改。
