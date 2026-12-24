<div align="center">
  <a href="https://lsky.pro">
    <img src="logo.png" width="80" height="80" alt="Lsky Pro+" />
  </a>
  <h1>Lsky Pro+</h1>
  <p>自部署的图床，单个程序文件运行，可以自用，也可以对外运营。</p>

  <p>
    <a href="https://lsky.pro">官网</a> · <a href="https://lsky.pro/docs/">文档</a> · <a href="https://demo.lsky.pro">在线演示</a> · <a href="https://github.com/huohuastudio/lsky-pro-releases/releases/latest">下载</a> · <a href="https://github.com/huohuastudio/lsky-pro-releases/issues">反馈</a>
  </p>

  <p>
    <a href="https://github.com/huohuastudio/lsky-pro-releases/releases/latest"><img src="https://img.shields.io/github/v/release/huohuastudio/lsky-pro-releases?include_prereleases&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC" alt="最新版本" /></a>
  </p>
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/gallery-dark.webp" />
  <img src="screenshots/gallery-light.webp" alt="Lsky Pro+ 的图库界面" />
</picture>

> 3.0 是完全重写后的第一个版本，暂不建议直接用于生产环境。3.x 不能从 2.x 原地升级，需要全新安装后导入旧数据，见[从旧版导入](https://lsky.pro/docs/import)。

## 功能

- 单个程序文件，不需要 PHP 和图片处理扩展；数据库支持 SQLite、MySQL、MariaDB、PostgreSQL
- 上传、处理规则、水印、格式转换，输出 JPEG、PNG、WebP、AVIF
- 时间线、相册、智能相册、全文搜索、相似图片检测
- 10 种存储驱动，存储之间迁移，自动刷新 CDN
- 图片审核、AI 标签与描述、文字识别
- 注册、角色组、会员套餐和多种支付渠道
- `/api/v3`、MCP，兼容 V1 上传接口

完整内容见[介绍](https://lsky.pro/docs/introduce)。在线演示：[demo.lsky.pro](https://demo.lsky.pro)，账号 `admin` 或 `user`，密码 `lsky-demo`，不开放上传。

## 安装

Docker（x86_64、arm64）使用镜像 `0xxb/lsky-pro:3`。`latest` 是旧版 2.x，请不要使用。

```sh
docker run -d --name lsky --restart unless-stopped --stop-timeout 60 -p 8000:8000 -e APP_URL=http://<服务器地址>:8000 -v ./lsky:/srv/lsky 0xxb/lsky-pro:3
docker logs lsky    # 日志中有安装令牌
```

打开 `APP_URL/setup`，输入安装令牌完成安装。也可以下载 Linux 安装包，解压后直接运行。详细步骤见[安装](https://lsky.pro/docs/install)和 [Docker 安装](https://lsky.pro/docs/docker)。

## 下载与校验

每个版本包含 `lsky_linux_amd64.tar.gz`、`lsky_linux_arm64.tar.gz` 和 `checksums.txt`。下载后在同一目录执行 `sha256sum -c --ignore-missing checksums.txt` 校验。在线升级时，程序还会用内置公钥验证安装包的签名。

## 授权

Lsky Pro+ 是商业软件，不开源，这个仓库用于发布安装包和收集反馈。

## 反馈

请在 [Issues](https://github.com/huohuastudio/lsky-pro-releases/issues/new/choose) 中按模板提交。Issue 是公开的，请不要粘贴密钥和授权码。安全漏洞请发邮件到 support@huohuastudio.com，不要公开提交。

## 许可协议

依据[《Lsky Pro+ 软件许可协议》](https://huohuastudio.com/products/lsky-pro/license)授权使用。Copyright © [Spark Studio](https://huohuastudio.com)。保留所有权利。
