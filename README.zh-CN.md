<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark-bg.svg">
    <img src="assets/logo-light-bg.svg" alt="HoldemForge" width="460">
  </picture>
</p>

<h3 align="center">德州扑克俱乐部平台 · 完整源码 · 自主部署</h3>

<p align="center">
  多人牌桌 · 私人俱乐部 · 管理后台 · Docker 一键部署<br>
  纯娱乐玩法，不涉及充值、提现和兑换
</p>

<p align="center">
  <a href="#联系我们"><b>联系我们</b></a> ·
  <a href="https://holdemforge.com">官网</a> ·
  <a href="#交付内容">交付内容</a> ·
  <a href="https://github.com/holdemforge/holdem-core">开源工具库</a> ·
  <a href="README.md">English</a>
</p>

---

## 简介

HoldemForge 是一套开箱即用的**德州扑克俱乐部平台**。玩家可以创建俱乐部、邀请好友组局；运营方在后台管理玩家、俱乐部和内容。我们交付完整源码，在你自己的服务器上运行一个脚本即可完成部署。

> **纯娱乐。** 系统中没有钱包，也没有充值、提现、兑换功能，筹码仅用于牌桌计分。

## 适合谁

| 如果你是 | 可以用它来 |
|---|---|
| 朋友局、社群牌局的组织者 | 换上自己的品牌，在自己的服务器上搭建专属俱乐部 |
| 休闲 / 社交游戏工作室 | 以一套成熟的多人对战底座起步，专注开发自己的特色功能 |
| 承接定制开发的团队 | 换皮后直接交付给客户 |
| 想深入学习实时多人游戏的开发者 | 研究一套完整的 Cocos Creator + Node.js + WebSocket 项目 |

## 功能

**俱乐部**：创建俱乐部或凭俱乐部号加入；任命管理员、管理成员；自定义名称、头像和公告；只有获得授权的成员才能开桌。

**牌桌**：无限注德州扑克，每桌可单独设置盲注、带入范围和座位数；支持 Straddle、带入需会长审批、思考加时、观战、桌内聊天、发发看、发两次（Run It Twice）、两手之间补充筹码、入座同 IP 检测；断线或切到后台后返回，自动重连。

**玩家**：手机号（支持国际区号）或邮箱验证码注册；找回密码；个人资料、头像和签名；历史牌局与生涯数据；通知和消息中心。

**运营**：超管后台（玩家、俱乐部、广告、官网内容、短信 / 邮件服务商、注册开关）；按俱乐部分配权限的普管后台；两套宣传官网。

**五种语言**：简体中文、繁體中文、English、日本語、한국어。

## 截图

### 牌桌

<p>
  <img src="assets/screenshots/table-your-turn.jpg" alt="轮到你出手：七人桌的操作盘" width="200">
  <img src="assets/screenshots/table-bet-sizing.jpg" alt="翻牌后选下注额" width="200">
  <img src="assets/screenshots/table-facing-all-in.jpg" alt="面对全下" width="200">
  <img src="assets/screenshots/table-two-pair-wins.jpg" alt="两对赢下底池" width="200">
</p>

### 俱乐部与大厅

<p>
  <img src="assets/screenshots/login.jpg" alt="登录" width="200">
  <img src="assets/screenshots/inbox.jpg" alt="消息" width="200">
  <img src="assets/screenshots/tables.jpg" alt="进行中的牌桌" width="200">
  <img src="assets/screenshots/stats.jpg" alt="生涯数据" width="200">
</p>

## 技术栈

| 模块 | 技术 |
|---|---|
| 玩家端 | Cocos Creator + TypeScript（网页 / H5） |
| 游戏服务器 | Node.js，WebSocket 实时通信 |
| 管理后台、官网 | Node.js |
| 数据 | MySQL、Redis |
| 部署 | Docker Compose，共 8 个容器，仅网关对外开放 |

## 部署

- **一个脚本完成安装**：`install.sh` 首次运行时自动生成全部密钥，可自动申请 HTTPS 证书，安装完成后自动自检；再次运行只重建有改动的服务。
- **代码中不含任何第三方密钥**：短信、邮件服务商在部署完成后到后台填写即可。
- **更换域名无需重新打包客户端**：服务器地址在部署时配置。
- **更换品牌只需改一处**：平台名称是一个配置项，图片按清单同名替换即可。
- **环境要求**：一台 Linux 服务器和一个域名，详细步骤见随附的部署指南。

## 交付内容

- 完整源码：玩家端、游戏服务器、超管后台、普管后台、两套官网
- 一键部署包，附空数据库结构
- 部署指南、换品牌清单、开源组件许可清单
- 干净的源码快照：不含测试数据，不含第三方密钥

价格、授权方式和售后支持，欢迎[联系我们](#联系我们)。

## 开源项目

[**holdem-core**](https://github.com/holdemforge/holdem-core)：我们开源的德州扑克工具库（TypeScript），提供牌型判断（单核每秒约 2000 万手，已对全部 133,784,560 种七张牌组合做穷举验证）、精确胜率计算、边池结算和无偏洗牌。MIT 许可。

## 我们不做的事

- 不包含、也不提供任何真钱功能。
- 不面向赌博用途销售，也不为此提供任何协助；在当地运营是否合规，由买家自行负责。

## 关于我们

HoldemForge 是一家独立的扑克软件工作室，作品包括这套平台、配套的部署工具，以及上面介绍的开源工具库。

## 联系我们

- 邮箱：[hello@holdemforge.com](mailto:hello@holdemforge.com)
- Telegram：[@holdemforge](https://t.me/holdemforge)
- 官网：[holdemforge.com](https://holdemforge.com)

我们会在 24 小时内回复。
