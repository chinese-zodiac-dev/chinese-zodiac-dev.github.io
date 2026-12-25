# downloads

十二生肖工具的 apt 软件源，支持 Debian 和 Ubuntu，amd64 和 arm64。

目前提供 **rooster-agent**：看好几台 Linux 机器的监控的采集端，装在每台机器上采集 CPU、内存、温度、硬盘健康、流量、容器、系统服务、进程和错误日志。rooster 本体还在测试中，源码不公开。

安装出问题或有建议，到本仓库的 [Issues](https://github.com/chinese-zodiac-dev/downloads/issues) 反馈。

## 安装

每台机器先添加一次软件源：

```bash
sudo curl -fsSLo /etc/apt/keyrings/zodiac.asc https://chinese-zodiac-dev.github.io/downloads/key.asc
echo "deb [signed-by=/etc/apt/keyrings/zodiac.asc] https://chinese-zodiac-dev.github.io/downloads stable main" | sudo tee /etc/apt/sources.list.d/zodiac.list
sudo apt update
```

然后安装要用的工具：

| 工具 | 做什么 | 安装和升级 |
| --- | --- | --- |
| rooster-agent | 采集这台机器的状态，在本机查看，也可以推送给 rooster server | `sudo apt install rooster-agent` |

升级前先运行 `sudo apt update`。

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
