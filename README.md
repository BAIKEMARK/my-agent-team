# my-agent-team：在 OpenCode 里搭一支多模型 AI 团队

在一个对话窗口里，指挥多个不同厂家的模型分工协作：并行各看各的、背靠背碰撞思路、切断前文独立挑错。基于 [OpenCode](https://opencode.ai) 桌面端，不用命令行。

**只要两样东西：** OpenCode 桌面端 + 任意一个兼容 OpenAI 接口的 API Key（单家厂商、聚合平台、公司内部网关都行）。

---

## 一、3 步上手

### 第 1 步：安装 OpenCode 桌面端
https://opencode.ai/download （Windows / macOS / Linux）。

### 第 2 步：让 AI 帮你装好配置
在桌面端打开一个**全英文路径的空文件夹**，把下面这句发给 OpenCode 自带的免费模型（把 `<仓库地址>` 换成本仓库链接）：

> 请帮我从 `<仓库地址>` 下载 `opencode.json`、`.opencode/agents/` 目录和 `api_key.example.txt` 到当前文件夹。装完检查文件是否齐全，并告诉我接口地址和 API Key 分别填在哪里。

### 第 3 步：填接口地址和 API Key
1. 用记事本打开 `opencode.json`，找到 `providers.myai.settings.baseURL`，把 `https://你的接口地址/v1` 换成你的服务商给的接口地址。
2. 把 `api_key.example.txt` 复制一份，改名为 `api_key.txt`，里面只放你的 API Key，保存。
3. 重启 OpenCode，重新打开这个文件夹。输入框左下角显示 `Leader` 和 `My AI Provider`，就位了。

> `api_key.txt` 已写入 `.gitignore`，不会被提交。但不要把它发给别人。
> 本模板不读取 `.env` 文件。实测 OpenCode 不会自动加载项目里的 `.env`，所以密钥统一放 `api_key.txt`。

### 模型名要对得上
`opencode.json` 里每个模型有两个名字：

- 左边的名字（如 `glm-5.4`）是模板内部代号，角色文件通过它引用模型，不用改。
- `modelID`（如 `ZHIPU/GLM-5.4`）是发给服务商的真实模型名，**必须改成你的服务商文档里的写法**。不同平台对同一个模型的命名可能不一样。

---

## 二、阵容与用法

平时只和主控 `leader` 对话。输入 `/team` 看名单，或者直接说大白话：

| 角色 | 默认绑定 | 权限 | 怎么叫它 |
|---|---|---|---|
| `leader` 主控 | MiniMax-M4 | 可读写，调度并落盘 | 直接对话 |
| `researcher` 检索员 | DeepSeek-V4.1-Flash | 只读 | “把这堆资料先读一遍整理出重点” |
| `qwen4` / `qwen4-think` | Qwen4-Max（关思考 / 开思考） | 只读 | “问问 qwen4 怎么看” |
| `glm54` / `glm54-deep` | GLM-5.4（`low` / `high`） | 只读 | “叫 glm5.4 看一下” / “开深度思考挑挑错” |
| `minimax` | MiniMax-M4 | 只读 | “叫 MiniMax 看一下” |

内置命令：

- `/team`：列出当前团队名单和用法。
- `/pk <问题>`：主控表态前，并行让 `qwen4` 和 `glm54` 各自独立思考，汇总【共识】【分歧】【待核实风险】。
- `/review <文件或要求>`：切断前文讨论，让 `glm54-deep` 对照原始需求专挑硬伤。

---

## 三、加自己的模型、接多家服务商

### 加一个新模型（同一服务商）
在 `opencode.json` 的 `providers.myai.models` 里加一项：

```json
"my-model": {
  "modelID": "服务商文档里的模型名",
  "name": "显示名",
  "capabilities": { "tools": true },
  "limit": { "context": 128000, "output": 16384 }
}
```

然后在 `.opencode/agents/` 里复制一个顾问文件（比如 `glm54.md`），改文件名和开头的 `model: myai/my-model`，就能点名了。

### 接第二家服务商（多家订阅）
在 `providers` 里和 `myai` 并列再加一个块，换个名字，比如 `vendor2`：

```json
"vendor2": {
  "name": "第二家服务商",
  "package": "@ai-sdk/openai-compatible",
  "settings": {
    "baseURL": "第二家的接口地址",
    "apiKey": "{file:api_key_vendor2.txt}"
  },
  "models": {
    "some-model": { "modelID": "第二家文档里的模型名", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 16384 } }
  }
}
```

接着：

1. 新建 `api_key_vendor2.txt`，放第二家的 Key，并在 `.gitignore` 里加一行 `api_key_*.txt`。
2. 把想换到第二家的角色文件开头 `model: myai/xxx` 改成 `model: vendor2/some-model`。每个角色都可以单独指定来源，所以同一支团队里可以混用多家。
3. 想让主控也换，改 `opencode.json` 顶部的 `model` 和 `small_model`，以及 `leader.md`、`/team` 命令里的 `model`。

### 注意
- 思考档位（`variants` 里的 `body`）每家参数不同。新加的模型先不写 `variants`，跑通后再照服务商文档补。
- `reasoning_effort`、`enable_thinking` 这类参数乱传可能报 400，例如 GLM 不接受 `enable_thinking: false`。
- 只读顾问可以多挂几个，但别让多个模型同时写文件。

---

## 四、设计要点

1. **一行配置减少底噪**：`opencode.json` 里的 `skill: deny` 能避免 OpenCode 把本机其他工具的全局技能描述塞进每次请求（作者实测单次输入从 26,012 Token 降到 4,888 Token，实际数值与本机装的技能数量有关）。
2. **大小文件分流**：小材料直接让顾问读原文，避免转述失真；材料多时，先让低成本的 `researcher` 压成带行号的摘要，再交给旗舰顾问。
3. **顾问严格只读**：所有子 Agent 都显式 `deny` 了 `edit / write / bash / task / skill`，只看、不改。
4. **独立审阅不传讨论过程**：`/review` 只传原始需求和文件路径，避免顾问被前文带偏。

---

## 五、示例：作者自己的配置

作者用的是中国移动 MobileAI Token（MoMA）这类聚合入口：一个账户、一个 Key 调多家模型。模板里 `modelID` 的默认写法就是按这个入口的命名。如果你用的是同类入口，接口地址和模型名以对应平台文档为准。其他服务商同理，换 `baseURL`、`modelID` 即可。

---

## 六、目录结构

```text
my-agent-team/
├── opencode.json            # 服务商、模型、思考档位、快捷命令
├── api_key.example.txt      # 复制为 api_key.txt 后填入真实 Key（不会被提交）
├── .gitignore
├── README.md
└── .opencode/agents/
    ├── leader.md            # 主控
    ├── researcher.md        # 检索员
    ├── qwen4.md / qwen4-think.md
    ├── glm54.md / glm54-deep.md
    └── minimax.md
```
