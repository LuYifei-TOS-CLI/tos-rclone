# rclone for TerraMaster TOS

在终端使用 `rclone` 在本地目录、云盘和对象存储之间复制并校验文件。上游开发者为 Nick Craig-Wood，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-rclone/releases)

将示例路径替换为自己的目录。第一条命令预演复制，第二条执行复制，第三条检查文件内容是否一致。

```sh
rclone copy --dry-run /Volume1/照片 /Volume1/照片备份
rclone copy /Volume1/照片 /Volume1/照片备份
rclone check /Volume1/照片 /Volume1/照片备份
```

如需使用云存储，先运行 `rclone config` 配置远程存储，再将目标路径替换为 `远程名:目录`。 [上游使用手册](https://rclone.org/docs/)

## 隐私与来源

应用中心安装的是手动运行的命令。选择本地路径时，示例只读写 TNAS 上指定的文件。选择远程存储时，命令会与该存储服务通信，操作可能传输文件名、文件内容和校验信息。远程存储配置可能含访问令牌或凭据，用 `rclone config file` 查看配置文件位置并妥善保管。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://rclone.org/) · [上游源码](https://github.com/rclone/rclone)
