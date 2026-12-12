# Chrome 受管浏览器自动化

Chrome 浏览器自动化 Skill：复用宿主受管标签页、页面定位与交互，明确登录授权及运行环境边界。

<!-- project-support:start -->
> 如果本项目对你或你的 AI 开发有帮助，下载使用或借鉴后，欢迎点个 [Star](https://github.com/EagleRanger/chrome-local-automation-skill) 支持，也让更多有同类需求的人找到它。
<!-- project-support:end -->

这是独立的软件自动化项目，源文件、安装包和版本在本仓库分别维护。总合集只提供[项目分类索引](https://github.com/EagleRanger/windows-app-automation-skills)，不替代本仓库。

## 包含内容

- [chrome-local-automation](skills/chrome-local-automation/SKILL.md)

## v1.0.1 更新

用完整网址核对受管标签页的协议、主机、端口和路径。目标明确指定查询参数或片段时也会核对。脚本保留原有正则表达式用法，建议优先传完整网址。安装器在复制前检查冲突。

## 下载与安装

请在[本项目 Release](https://github.com/EagleRanger/chrome-local-automation-skill/releases/latest) 的 Assets 选择以 `chrome-local-automation-skill-v` 开头的 ZIP。核对 SHA-256 后解压到空目录。v1.0.1 安装包支持逐文件校验，在解压目录执行以下命令。

```powershell
python -B .\verify_distribution.py
pwsh -File .\install.ps1 -All -WhatIf
```

校验显示 `"verified": true` 且无冲突后，执行 `pwsh -File .\install.ps1 -All`。需 PowerShell 7，文件自检需 Python 3，脚本使用 Node.js。安装器仅复制本项目的一个 Skill。可用 `-Destination` 指定空目录试装，重复安装会跳过内容相同的目录。

升级前将旧版备份至 Skill 搜索路径之外，核对后先移出旧目录再安装。出现问题时先移出新版并恢复原备份。保留个人配置和其他浏览器工具。

## 使用条件与边界

依赖宿主支持的受管浏览器工具，不是独立 CDP 服务或浏览器内核。登录与验证码由接收方完成，不能用未验证坐标代替页面定位。

保留原 Skill 里的实测版本和失败边界；迁移包安装通过不等于接收方电脑已完成真实应用连接或业务验收。仅在当前用户授权范围内操作，保护已有文件与窗口。

## 来源、许可与贡献

见 [分项许可与来源](LICENSES.md)，以及各 Skill 保留的第三方说明。本包不含账号、密码、API 密钥、Cookie、生产图纸、私人日志和本机缓存。

EagleRanger 提出需求和验收；OpenAI Codex 协助整理、包装与校审。本次只完成离线验证。
