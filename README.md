# xhelper

面向 X 创作者的内容工作台：选题 → 理解 → 改写 → 编排 → 素材 → 发布 → 复盘，一条流水线完成。
本地运行，不依赖 X API，账号与数据都留在自己的电脑上。

## 下载安装包


**免费试用找群作者要密码** ：[https://bcnmzhj7bvqn.feishu.cn/wiki/Pl8JwpPeXiChqgkZfYdcoeiKnIe](https://xiaoyukejiku.lanzoub.com/b030qsj9zc)

**作者微信** :Solhawk

**需要辅导请报名训练营**  https://bcnmzhj7bvqn.feishu.cn/wiki/Pl8JwpPeXiChqgkZfYdcoeiKnIe

| 平台 | 安装包 |
| --- | --- |
| Windows 10 / 11（x64） | `xhelper-0.2.4.zip` |
| macOS 苹果芯片（M 系列） | `xhelper-0.2.4-macos-arm64.tar.gz` |
| macOS 英特尔芯片 | `xhelper-0.2.4-macos-x64.tar.gz` |

解压后按包内 `使用说明.txt` 操作：

1. **macOS 首次运行**：双击 `setup.command` 完成去隔离与本地签名（Windows 跳过）
2. **安装插件**：`chrome://extensions` → 开发者模式 → 加载已解压的扩展程序 → 选择 `extension` 文件夹
3. **填写 DeepSeek Key（可选）**：编辑 `.env` 中的 `DEEPSEEK_API_KEY`
4. **启动服务**：Windows 双击 `start-server.bat`（或 `start-server-hidden.vbs` 静默运行）；macOS 双击 `start-server.command`（或 `start-server-hidden.command`）
5. **激活授权**：插件选项页复制机器码 → 粘贴授权码 → 导入
6. **在程序打开的 Chrome 窗口里登录一次 X**

## 版本与授权

- 首次运行自动获得 **30 条 thread 试用额度**（不限时间）：试用期可用手动创作，自动创作需正式授权
- 授权为离线一机一码（Ed25519 验签），换电脑需重新签发，到期时间不变
- 支持 Windows 10 / 11 与 macOS 12+（Apple 芯片 / Intel）

## 相关链接

- 产品介绍与功能全览：https://37jula2q9thiwbh9i41.traesite.cn
- 问题反馈：请在本仓库提 Issue

## 说明

本仓库仅用于分发安装包与版本说明，不包含源码。请遵守 X 的服务条款与当地法律。
