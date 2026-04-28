# QQ Bot — AstrBot + NapCatQQ

基于 [AstrBot](https://github.com/AstrBotDevs/AstrBot) + [NapCatQQ](https://github.com/NapNeko/NapCatQQ) 的 QQ 聊天机器人，使用 Docker Compose 部署，支持自定义人设（Persona）系统。

## 目录结构

```
qq_bot/
├── docker-compose.yml          # Docker 部署配置（AstrBot + NapCat）
├── switch_persona.py           # 人设切换脚本
├── README.md                   # 本文件
├── .gitignore                  # Git 忽略规则
│
├── AstrBot/                    # AstrBot 数据目录（Docker 卷挂载）
│   └── data/
│       ├── cmd_config.json         # 主配置文件（含 API Key，不入库）
│       ├── cmd_config.example.json # 配置模板（可提交）
│       ├── plugins.json            # 插件注册表
│       ├── skills.json             # 技能配置
│       └── mcp_server.json         # MCP 服务配置
│
├── astrbot_patches/            # AstrBot 源码补丁
│   └── core/
│       └── astr_main_agent.py  # 人设强化注入补丁
│
├── personas/                   # 人设模板库
│   ├── furina.txt              # 芙宁娜（原神）人设
│   └── default.txt             # 默认助手人设
│
├── napcat/                     # NapCat Docker 运行时配置（不入库）
├── napcatqq/                   # NapCat 本地安装（不入库）
└── ntqq/                       # QQ 运行时数据（不入库）
```

## 快速开始

### 1. 配置

```bash
# 将配置模板复制为实际配置并填入 API Key
cp AstrBot/data/cmd_config.example.json AstrBot/data/cmd_config.json
# 编辑 cmd_config.json，填入你的 API Key、QQ 号等
```

### 2. 启动

```bash
docker compose up -d
```

### 3. 登录 QQ

打开 NapCat WebUI `http://localhost:6098`，用机器人 QQ 号扫码登录。

## 人设管理

### 切换人设

```bash
# 列出可用人设
python switch_persona.py --list

# 切换到指定人设
python switch_persona.py --name furina

# 从任意文件加载人设
python switch_persona.py --file ./my_custom_persona.txt

# 切换后重启生效
docker compose restart astrbot
```

### 添加新人设

1. 在 `personas/` 目录下创建新的 `.txt` 文件，写入人设内容
2. 运行 `python switch_persona.py --name <文件名不含扩展名>`
3. 运行 `docker compose restart astrbot`

### 人设强化机制

每次 LLM 请求时，AstrBot 会自动：

1. 将人设文本作为 `role: system` 注入到消息列表最顶端
2. 在末尾追加最高优先级约束指令，防止角色偏移
3. 上下文窗口截断时，系统消息不会被裁剪

相关代码见 `astrbot_patches/core/astr_main_agent.py`。

## 常用命令

| 命令 | 说明 |
|------|------|
| `docker compose up -d` | 启动所有服务 |
| `docker compose down` | 停止所有服务 |
| `docker compose restart astrbot` | 重启 AstrBot（人设修改后） |
| `docker compose logs -f astrbot` | 实时查看 AstrBot 日志 |
| `docker compose logs -f napcat` | 实时查看 NapCat 日志 |
| `docker ps` | 查看容器运行状态 |

## 端口说明

| 端口 | 服务 | 说明 |
|------|------|------|
| 6185 | AstrBot WebUI | 管理面板 http://localhost:6185 |
| 6098 | NapCat WebUI | QQ 扫码登录 http://localhost:6098 |
| 6199 | AstrBot WebSocket | NapCat 内部连接（Docker 网络内） |
