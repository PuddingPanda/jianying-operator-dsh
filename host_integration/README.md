# DSH 接入壳

## 文件

- `mcp.template.json`：DSH `mcp-manager.servers` 动态注册模板（`transport: "stdio"`）。
- `cordis.patch.template.yml`：DSH `cordis.patch.yml` 静态 client 行模板（仅在未使用 mcp-manager 动态注册时参考）。
- `skill/jianying-operator/SKILL.md`：Agent 行为规范（第 0 步首响、五确认点、快速模式三红线、隐私分级、不假成功）。
- `install.py`：默认 dry-run；`--apply` 安装 `~/.dsh/skills/jianying-operator/SKILL.md` 并生成 `host_integration/mcp.rendered.json`。脚本不直接修改 DSH profile。
- `contract_smoke.py`：解析 `mcp-manager` 模板并真实拉起 stdio MCP 代理，验证初始化、30 工具、能力探测、项目往返与快速模式门禁。

## 注册到 DSH

1. 在仓库 venv 中执行：

```powershell
pip install -r requirements.txt
python host_integration\install.py --apply
```

2. 打开 `host_integration/mcp.rendered.json`，将 `mcp-manager.servers.jianying-operator` 合并到 DSH 的 `mcp-manager` 设置（字段：`transport`、`command`、`args`、`env`、`cwd`、`enabled`、`toolCallTimeoutMs`）。若本机 DSH 版本要求 `type` 而非 `transport`，按现有 `mcp-manager` 条目字段名调整。
3. 如果使用静态 profile，则参考 `host_integration/cordis.patch.template.yml`，按 `~/.dsh/profiles/<profile>/cordis.patch.yml` 现有 MCP client 段的字段习惯校准后合并；写入前先备份。
4. 重启 DSH，确认 MCP 管理器中 `jianying-operator` 已启用且工具数为 30；确认 `~/.dsh/skills/jianying-operator/SKILL.md` 已被识别。
5. 静态/动态注册只需二选一，避免重复注册同名 server。

## 命令

```powershell
python host_integration\install.py            # 演练
python host_integration\install.py --apply    # 安装 Skill + 生成 mcp.rendered.json
python host_integration\contract_smoke.py     # 按 mcp-manager 模板契约空跑
```

## 手工验证清单

1. DSH 内调用 `jy_get_capabilities`，确认 `jianying.version` 在 12.1.x、`supported=true`、草稿根可定位。
2. 普通剪映请求仍走既有官方/其他技能；只有明确使用「剪映 Operator」或 `jy_*` 工具时才使用本 Skill。
3. 每个确认点应展示候选项 +「不调整」+「自行输入」，回答后先复述再确认；未确认前不出现写操作。
4. 快速模式只能由用户明确触发；即使触发，覆盖已有文件、云端发帧、删除类操作仍需单独确认。
5. 用 `jy_get_operation_log` 核对操作账本。

## 说明

- `install.py` 渲染模板时在 Windows 上自动把 `{{PYTHON}}` 替换为同目录的 `pythonw.exe`（存在时），避免宿主拉起 stdio MCP 代理时出现可见控制台窗口；守护进程同样使用 `pythonw.exe` + `CREATE_NO_WINDOW`，并在 1800 秒无活动后自动退出（环境变量 `JY_DAEMON_IDLE_TIMEOUT_S` 可调）。手工复制模板时请自行把 `command` 指向 `.venv\Scripts\pythonw.exe`。

DSH 的 `mcp-manager` 配置字段会随版本变化；本仓库依据 `transport/command/args/env/cwd/enabled/toolCallTimeoutMs` 槽位生成模板，最终以本机 DSH 现有配置为准。`contract_smoke.py` 验证模板解析出的 MCP 通信与工具契约，不代替 DSH 内加载确认。