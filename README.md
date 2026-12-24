# downloads

十二生肖工具的 apt 软件源，支持 Debian 和 Ubuntu，amd64 和 arm64。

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

升级前先运行 `sudo apt update`。卸载用 `sudo apt purge 工具名`。

## 不用这个软件源了

```bash
sudo rm /etc/apt/sources.list.d/zodiac.list /etc/apt/keyrings/zodiac.asc
```

安装包由 GitHub Actions 自动打包、签名、更新，不要手动改 `conf` 以外的文件。
