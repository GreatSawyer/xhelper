# xhelper

面向 X 创作者的内容工作台：选题 → 理解 → 改写 → 编排 → 素材 → 发布 → 复盘，一条流水线完成。
本地运行，不依赖 X API，账号与数据都留在自己的电脑上。

## 下载安装包

前往 [Releases](https://github.com/GreatSawyer/xhelper/releases/latest) 下载最新的 Windows 客户包（`xhelper-*-windows.zip`）。

解压后按包内 `使用说明.txt` 操作：

1. 安装插件：`chrome://extensions` → 开发者模式 → 加载已解压的扩展程序 → 选择 `extension` 文件夹
2. 填写 DeepSeek Key（可选）：编辑 `.env` 中的 `DEEPSEEK_API_KEY`
3. 启动服务：双击 `start-server.bat`，或 `start-server-hidden.vbs` 静默运行
4. 激活授权：插件选项页复制机器码 → 粘贴授权码 → 导入
5. 在程序打开的 Chrome 窗口里登录一次 X

## 版本与授权

- 首次运行自动开启 3 天试用：手动创作全流程可用，自动创作需正式授权
- 授权为离线一机一码，换电脑需重新签发，到期时间不变
- 支持 Windows 10 / 11

## 相关链接

- 产品介绍与功能全览：https://37jula2q9thiwbh9i41.traesite.cn
- 问题反馈：请在本仓库提 Issue

## 说明

本仓库仅用于分发安装包与版本说明，不包含源码。请遵守 X 的服务条款与当地法律。
