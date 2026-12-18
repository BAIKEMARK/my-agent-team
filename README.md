# my-agent-team：在 OpenCode 里搭一支多模型 AI 团队

在一个对话窗口里，指挥多个不同厂家的模型分工协作：并行各看各的、背靠背碰撞思路、切断前文独立挑错。基于 [OpenCode](https://opencode.ai) 桌面端，不用命令行。

**只要两样东西：** OpenCode 桌面端 + 任意一个兼容 OpenAI 接口的 API Key（单家厂商、聚合平台、公司内部网关都行）。

---

## 一、3 步上手

### 第 1 步：安装 OpenCode 桌面端
https://opencode.ai/download （Windows / macOS / Linux）。

### 第 2 步：让 AI 帮你装好配置
在桌面端打开一个**全英文路径的空文件夹**，把下面这句发给 OpenCode 自带的免费模型（把 `<仓库地址>` 换成本仓库链接）：

> 请帮我从 `<仓库地址>` 下载 `opencode.json` 和 `.opencode/agents/` 目录到当前文件夹。装完检查文件是否齐全，并告诉我接口地址和 API Key 分别填在哪里。

### 第 3 步：填接口地址和 API Key
用记事本打开 `opencode.json`，找到这两行：

```json
"baseURL": "https://你的接口地址/v1",
"apiKey": "你的 API Key"
```

换成你的服务商给的接口地址和 Key，保存。重启 OpenCode，重新打开这个文件夹。输入框左下角显示 `Leader` 和 `My AI Provider`，就位了。

> ⚠️ 填过真实 Key 的 `opencode.json` 不要发给别人，也不要上传到公开仓库。

### 模型名要对得上
`opencode.json` 里每个模型有两个名字：

- 左边的名字（如 `glm-5.4`）是模板内部代号，角色文件通过它引用模型，不用改。
- `modelID`（如 `ZHIPU/GLM-5.4`）是发给服务商的真实模型名，**必须改成你的服务商文档里的写法**。不同平台对同一个模型的命名可能不一样。

---

## 二、阵容与用法

平时只和主控 `leader` 对话。输入 `/team` 看名单，或者直接说大白话：

| 角色 | 默认绑定（示例） | 权限 | 怎么叫它 |
|---|---|---|---|
| `leader` 主控 | MiniMax-M4 | 可读写，调度并落盘 | 直接对话 |
| `researcher` 检索员 | DeepSeek-V4.1-Flash | 只读 | “把这堆资料先读一遍整理出重点” |
| `advisor-a` 顾问 A | Qwen4-Max（关思考） | 只读 | “问问 qwen4 怎么看” |
| `advisor-b` 顾问 B | GLM-5.4（轻思考） | 只读 | “叫 glm5.4 看一下” |
| `reviewer` 审阅员 | GLM-5.4（深度思考） | 只读 | “开深度思考挑挑错” |

**这里的模型只是示例。** 团队按“岗位”分工，不绑死某个模型，下面第三节教你换成自己的。

内置命令：

- `/team`：列出当前团队名单和用法。
- `/pk <问题>`：主控表态前，并行让 `advisor-a` 和 `advisor-b` 各自独立思考，汇总【共识】【分歧】【待核实风险】。
- `/review <文件或要求>`：切断前文讨论，让 `reviewer` 对照原始需求专挑硬伤。

---

## 三、换成你自己的模型

模型涉及三处，从上往下改：

### 1. 在 `opencode.json` 里登记模型
在 `providers.myai.models` 里加一项（或改现有的）：

```json
"my-model": {
  "modelID": "服务商文档里的模型名",
  "name": "显示名",
  "capabilities": { "tools": true },
  "limit": { "context": 128000, "output": 16384 }
}
```

- `my-model` 是你起的内部代号，下一步用它引用。
- `modelID` 必须是服务商文档里的真实模型名。

### 2. 在角色文件里指定谁用它
`.opencode/agents/` 里每个角色文件开头有一行 `model:`，改成 `myai/内部代号` 就行：

```text
model: myai/my-model
```

想让顾问 A 换成别的模型，只改 `advisor-a.md` 这一行。想多加一位顾问，复制 `advisor-a.md`，改文件名和 `model:`。主控的模型在 `opencode.json` 顶部的 `model` 和 `leader.md`；`small_model` 和 `/team` 命令是用来跑后台杂活和点名的，建议绑便宜的快模型。

### 3. 同步主控的“点将台”表
打开 `.opencode/agents/leader.md`，把标着“使用者改这里”的那张表里对应的“当前模型”和“用户可能的叫法”改成你的。主控靠这张表认人，不改的话你说“叫 xx 看一下”它可能派错。

### 接第二家服务商（多家订阅）
在 `providers` 里和 `myai` 并列再加一个块，换个名字，比如 `vendor2`：

```json
"vendor2": {
  "name": "第二家服务商",
  "package": "@ai-sdk/openai-compatible",
  "settings": {
    "baseURL": "第二家的接口地址",
    "apiKey": "第二家的 API Key"
  },
  "models": {
    "some-model": { "modelID": "第二家文档里的模型名", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 16384 } }
  }
}
```

然后把想用它的角色文件里的 `model:` 改成 `vendor2/some-model`。每个角色可以单独指定来源，同一支团队里可以混用多家。

### 注意
- **思考档位。** 默认示例里写了 `#fast`、`#low`、`#high` 这样的后缀，对应 `opencode.json` 里 `variants` 的 `id`。不同厂家的思考参数不同，换了模型后，先把后缀去掉（`model: myai/my-model`）跑通，再照服务商文档补 `variants`。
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
├── opencode.json            # 接口地址、API Key、模型、思考档位、快捷命令（填写入口）
├── README.md
├── materials/               # 示例材料（简历和 JD），可删
└── .opencode/agents/
    ├── leader.md            # 主控（含点将台表，换模型要同步改）
    ├── researcher.md        # 检索员
    ├── advisor-a.md         # 顾问 A
    ├── advisor-b.md         # 顾问 B
    └── reviewer.md          # 审阅员
```