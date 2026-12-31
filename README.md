# RoamBunny Windows 内测版

[下载 1.6.0 Beta 3（Windows x64）](https://github.com/royaldisser/roambunny-windows-beta/releases/tag/v1.6.0-beta.3)

本版供演示和小范围试用。欢迎体验邮箱登录、桌面对话、文件打开与另存为。请用测试资料体验，避免提交敏感信息。

## 下载与校验

1. 在上方预发布页面的 **Assets** 下，把 `RoamBunny-1.6.0-Beta3-Windows-x64.exe` 和 `SHA256SUMS.txt` 下载到同一文件夹。
2. 在该文件夹中打开 PowerShell，运行下面的命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\RoamBunny-1.6.0-Beta3-Windows-x64.exe
Get-Content -LiteralPath .\SHA256SUMS.txt
```

核对第一条命令输出的 Hash 与清单中对应文件名前的 64 位值。字母大小写不影响结果。若不一致，请停止安装。

## 安装与卸载

1. 确认下载来源和校验值后，双击安装器。本版未签名，首次打开时 Windows 可能弹出蓝色提示。确认信任本次下载后，可点「更多信息」，再点「仍要运行」。若设备策略禁止运行，请联系管理员。
2. 按提示安装，在开始菜单打开 **RoamBunny Beta**，使用邮箱和密码登录。内测版使用独立安装目录，不覆盖 1.4 旧版。若已装同名 Beta，请先关闭并卸载该 Beta。
3. 如需卸载，退出程序，在 Windows 设置的「应用」中找到 RoamBunny Beta，选择「卸载」。

## 已知限制与反馈

- 安装器未签名，系统通知尚未实现。
- 桌面端第三方登录关闭。页面上的第三方入口仅供官网登录，无法直接登录桌面客户端。
- 遇到问题，请通过 RoamBunny **站内信**反馈。请注明 Windows 版本、内测版本、操作步骤和看到的现象。截图请遮住邮箱等个人信息，请勿发送密码或验证码。
