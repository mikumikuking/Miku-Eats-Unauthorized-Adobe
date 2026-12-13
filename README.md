# Miku Eats Unauthorized Adobe

Miku Eats Unauthorized Adobe（原「程序联网开关」）是一款 Windows 桌面工具。选中本机的 `.exe` 或指向它的桌面快捷方式，点一次「阻止出站」，即可为该程序添加 IPv4 和 IPv6 出站阻止规则。需要恢复时，可以在同一个窗口撤销。

工具使用 Windows 筛选平台（WFP），依赖正在运行的基本筛选引擎（BFE），无需启用 Windows Defender 防火墙服务。 [Windows 筛选平台文档](https://learn.microsoft.com/en-us/windows/win32/fwp/windows-filtering-platform-start-page)

## 下载与运行

在最新正式版的 **Assets** 中下载 `MikuEatsUnauthorizedAdobe.exe`。双击运行并按 Windows 提示确认管理员权限。工具无需安装。 [下载正式版](https://github.com/mikumikuking/Miku-Eats-Unauthorized-Adobe/releases/latest)

## 阻止或恢复联网

1. 点击「浏览…」，选择要管理的程序，核对窗口中显示的实际 `.exe` 路径。
2. 如需保留本机通信，先勾选「保留本机回环通信（localhost）」，再点击「阻止出站」。若该程序已有规则，点「更新规则」应用改动。勾选后，规则拦截该程序直接连到本机以外的地址，并保留本机回环通信。
3. 规则添加成功后会出现在「本工具的规则」列表中。退出并重新启动该程序即可验证效果。
4. 要恢复联网，在列表中选中该程序，点击「撤销阻止」。这会移除本工具为该程序添加的出站规则。

规则会在关闭工具或重启电脑后保留。如果不再使用工具，请先撤销相关规则，再删除工具文件。 [WFP 持久规则文档](https://learn.microsoft.com/en-us/windows/win32/fwp/object-management#object-lifetimes)

## 常见问题

**为什么提示 BFE 未运行或缺失？**  
基本筛选引擎（BFE）是添加、读取和撤销规则所需的 Windows 组件。它停止或缺失时，工具无法管理规则。

**为什么拦截后还有联网活动？**  
规则按所选 `.exe` 的路径匹配。程序更新后如果换了路径，或者程序通过独立的后台进程联网，原规则就覆盖不到对应的进程。 保留回环时，本机代理也可能独立发起对外连接。

## 已知兼容性问题

After Effects 2025（25.0）在拦截全部出站连接时可能出现启动未响应。兼容性预览版已在多台电脑上通过实际使用验证，`v1.2.0` 正式版沿用相同的规则逻辑。对于 `AfterFX.exe`，可以勾选「保留本机回环通信」来保留 localhost 上的连接。

如果仍遇到未响应，在工具中选中 `AfterFX.exe`，点击「撤销阻止」，再完全退出并重新打开 AE。

## 免责声明

请仅在你有权管理的设备上使用，并遵守所用软件的许可条款。阻止出站连接可能影响登录、更新和云同步。工具按现状提供，不同 Windows 配置下的兼容性与拦截效果可能不同。

## 署名

工具由 OpenAI Codex 编写。 [查看 Codex 的 GitHub 主页](https://github.com/codex)
