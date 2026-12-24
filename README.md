# Lsky Pro+ 发布包

兰空图床（Lsky Pro+）3.x 的安装包发布在本仓库的 [Releases](https://github.com/huohuastudio/lsky-pro-releases/releases) 中。本仓库不含源代码。

- 官网：<https://lsky.pro>
- 在线演示：<https://demo.lsky.pro>
- 授权与购买：<https://huohuastudio.com/products/lsky-pro>

Lsky Pro+ 是商业软件，需要授权才能使用。新站点安装后可以在安装向导中激活授权或申请试用。

## 文件

每个版本包含以下三个文件。文件名不带版本号，下面的地址始终指向最新版本：

| 文件 | 内容 | 固定地址 |
|---|---|---|
| `lsky_linux_amd64.tar.gz` | x86_64 Linux 安装包 | <https://github.com/huohuastudio/lsky-pro-releases/releases/latest/download/lsky_linux_amd64.tar.gz> |
| `lsky_linux_arm64.tar.gz` | arm64（aarch64）Linux 安装包 | <https://github.com/huohuastudio/lsky-pro-releases/releases/latest/download/lsky_linux_arm64.tar.gz> |
| `checksums.txt` | 两个安装包的 SHA-256 | <https://github.com/huohuastudio/lsky-pro-releases/releases/latest/download/checksums.txt> |

安装包解压后是 `lsky_<版本号>_linux_<架构>/` 目录：

| 路径 | 内容 |
|---|---|
| `lsky` | 程序。静态链接，不依赖系统库，可在任意 x86_64 或 arm64 Linux 上运行 |
| `lsky.sig` | 程序的离线签名，在线升级时验证 |
| `.env.example` | 配置文件示例，首次部署时复制为 `.env` |
| `CHANGELOG.md` | 更新日志 |
| `NOTICE`、`licenses/` | 版权说明和第三方组件的许可证 |

测试版（版本号带 `-beta`、`-rc`）同样发布在这里，只有当前运行测试版的站点会收到测试版的更新提示。

## 校验

下载安装包和 `checksums.txt` 后，在同一目录执行：

```sh
sha256sum -c --ignore-missing checksums.txt
```

macOS 上使用 `shasum -a 256 -c --ignore-missing checksums.txt`。输出 `OK` 表示文件完整。

在线升级时，程序除核对授权中心提供的 SHA-256 外，还用内置的发布公钥验证包内的 `lsky.sig`，签名不符时不会安装。

## 安装与升级

部署、升级、备份和恢复的步骤见官网的文档。已安装的站点可以在"系统设置 › 关于"中检查更新并在线升级，也可以执行 `./lsky upgrade`。

## 反馈

问题和建议请提交到本仓库的 [Issues](https://github.com/huohuastudio/lsky-pro-releases/issues)。涉及授权、付款的问题请通过官网联系我们。
