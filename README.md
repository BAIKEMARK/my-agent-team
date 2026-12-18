# my-agent-team：在 OpenCode 里搭一支多模型 AI 团队

在一个对话窗口里，指挥多个不同厂家的模型分工协作：并行各看各的、背靠背碰撞思路、切断前文独立挑错。基于 [OpenCode](https://opencode.ai) 桌面端，不用命令行。

**只要两样东西：** OpenCode 桌面端 + 能调用多个模型的 API Key。下面两种情况都支持：

- **情况 A：一个 Key 调多家模型**（聚合平台，如中国移动 MobileAI Token、各类模型聚合平台、公司内部网关）。
- **情况 B：各家模型分别订阅**（智谱一个 Key、通义一个 Key、DeepSeek 一个 Key……）。

---

## 一、3 步上手

### 第 1 步：安装 OpenCode 桌面端
https://opencode.ai/download （Windows / macOS / Linux）。

### 第 2 步：一句话让 AI 装好并带你配置
先在电脑上新建一个**路径里没有中文的空文件夹**（比如 `D:\my-agent-team`，中文路径日志容易乱码）。打开 OpenCode 桌面端，点输入框左下角的项目目录，选“添加项目”（快捷键 Ctrl+O），切换到刚新建的文件夹。然后把下面这句发给 OpenCode 自带的免费模型：

> 请帮我把 https://github.com/BAIKEMARK/my-agent-team 这个仓库的内容（opencode.json、README.md、.opencode/agents/）下载到当前文件夹，然后阅读 README.md，按里面“给 AI 的引导流程”一步步引导我配置模型、组建我的 AI 团队。

### 第 3 步：跟着 AI 回答几个问题
它会一次问你一个问题：你有哪些 Key、想用哪些模型、每个模型干什么活。答完它帮你改好配置。你只需要自己把 API Key 填进它指出的那个位置，保存，重启 OpenCode，重新打开这个文件夹。输入框左下角显示 `Leader` 和你的服务商名称，就位了。

> ⚠️ 填过真实 Key 的 `opencode.json` 不要发给别人，也不要上传到公开仓库。

想自己动手的话，直接看第三节，每一步都有示例。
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

团队按“岗位”分工，模型只是示例，可以换成任何你有的模型（见第三节）。

内置命令：

- `/team`：列出当前团队名单和用法。
- `/pk <问题>`：主控表态前，并行让 `advisor-a` 和 `advisor-b` 各自独立思考，汇总【共识】【分歧】【待核实风险】。
- `/review <文件或要求>`：切断前文讨论，让 `reviewer` 对照原始需求专挑硬伤。

---

## 三、配置指南（用户和 AI 都按这一节操作）

### 3.1 先搞清楚：模型是怎么和角色绑起来的

一共三层，从下往上引用：

```text
① opencode.json 的 providers.<服务商ID>.models.<模型代号>
        │   服务商ID：你自己起的名字（模板里是 myai）
        │   模型代号：你自己起的名字（如 glm-5.4）
        │   modelID：发给服务商的真实模型名（必须照官方文档写）
        ▼
② .opencode/agents/<角色>.md 开头的  model: <服务商ID>/<模型代号>[#思考档位]
        │   例：model: myai/glm-5.4#low
        ▼
③ .opencode/agents/leader.md 里的“点将台”表
           告诉主控：每个角色现在是谁、用户会怎么称呼它
```

- ① 决定“有哪些模型可用、怎么连接”，②决定“哪个角色用哪个模型”，③让主控认得人。
- 换模型 = 改①的 `modelID`（或新增一项）+ 改②的 `model:` 一行 + 同步③的表。
- `opencode.json` 顶部的 `model`（主控）和 `small_model`（后台杂活）、`/team` 命令里的 `model`，也是 `<服务商ID>/<模型代号>` 的写法。
- 末尾的 `#fast`、`#low`、`#high` 是思考档位，对应模型里 `variants` 的 `id`。不同厂家的思考参数不同，换了模型后建议先去掉后缀跑通，再按服务商文档补。

### 3.2 情况 A：一个 Key 调多家模型

只需要一个服务商块，所有模型都放在它下面。把 `opencode.json` 里 `providers.myai` 改成：

```json
"myai": {
  "name": "我的聚合平台",
  "package": "@ai-sdk/openai-compatible",
  "settings": {
    "baseURL": "https://moma.cmecloud.cn/cmt/v1",
    "apiKey": "sk-你的真实Key"
  },
  "models": {
    "glm-5.4": { "modelID": "ZHIPU/GLM-5.4", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 16384 } },
    "qwen4-max": { "modelID": "Qwen/Qwen4-Max", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 16384 } },
    "minimax-m4": { "modelID": "MiniMax/MiniMax-M4", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 16384 } },
    "deepseek-v4.1-flash": { "modelID": "DeepSeek-V4.1-Flash", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 8192 } }
  }
}
```

要点：

- 示例用的是中国移动 MobileAI Token（MoMA）的接口地址。换别的聚合平台，改 `baseURL` 和 `modelID` 即可，**接口地址和模型名以该平台文档为准**。
- 同一个平台里不同模型的 `modelID` 命名往往不统一（有的带厂商前缀，有的不带），请从平台的模型列表里逐个复制。
- 角色文件的 `model:` 全部以 `myai/` 开头，不用改前缀，只改后面的模型代号。

### 3.3 情况 B：各家模型分别订阅

每家一个服务商块，各自一个 Key、一个接口地址，并列写在 `providers` 里：

```json
"providers": {
  "zhipu": {
    "name": "智谱",
    "package": "@ai-sdk/openai-compatible",
    "settings": {
      "baseURL": "https://open.bigmodel.cn/api/paas/v4",
      "apiKey": "智谱的 Key"
    },
    "models": {
      "glm-5.4": { "modelID": "智谱文档里的模型名", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 16384 } }
    }
  },
  "qwen": {
    "name": "通义千问",
    "package": "@ai-sdk/openai-compatible",
    "settings": {
      "baseURL": "https://dashscope.aliyuncs.com/compatible-mode/v1",
      "apiKey": "通义的 Key"
    },
    "models": {
      "qwen4-max": { "modelID": "通义文档里的模型名", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 16384 } }
    }
  },
  "deepseek": {
    "name": "DeepSeek",
    "package": "@ai-sdk/openai-compatible",
    "settings": {
      "baseURL": "https://api.deepseek.com/v1",
      "apiKey": "DeepSeek 的 Key"
    },
    "models": {
      "deepseek-flash": { "modelID": "DeepSeek 文档里的模型名", "capabilities": { "tools": true }, "limit": { "context": 128000, "output": 8192 } }
    }
  }
}
```

接着，把每个角色文件的 `model:` 前缀改成对应服务商：

| 角色文件 | 改成 |
|---|---|
| `advisor-a.md` | `model: qwen/qwen4-max` |
| `advisor-b.md` | `model: zhipu/glm-5.4` |
| `reviewer.md` | `model: zhipu/glm-5.4` |
| `researcher.md` | `model: deepseek/deepseek-flash` |
| `leader.md` 和 `opencode.json` 顶部的 `model` | 选一个你想当主控的，如 `zhipu/glm-5.4` |
| `opencode.json` 顶部的 `small_model`、`/team` 命令里的 `model` | 选一个便宜的快模型，如 `deepseek/deepseek-flash` |

要点：

- 示例里的接口地址是写作时的常见地址，**请以各家官方文档为准**，并且只填你确实订阅了的厂家。
- 每个角色可以单独指定来源，所以同一支团队里可以随意混用多家。
- 删掉用不到的服务商块即可，没订阅的不要留着占位。

### 3.4 最后一步：同步主控的“点将台”表

打开 `.opencode/agents/leader.md`，把“使用者改这里”那张表里每个角色的“当前模型”和“用户可能的叫法”改成你实际配置的。主控靠这张表认人。不改不会报错，但你说“叫 xx 看一下”时可能派错人。

### 3.5 给 AI 的引导流程（正在帮用户配置的 AI，请按这个做）

目标：带着用户把模型和 Key 配好、组建出他自己的团队。用户多半不懂配置，请用大白话，**一次只问一个问题**，每一步说完做了什么。

**第 0 步：确认文件齐全。** 当前文件夹里应有 `opencode.json`、`README.md`、`.opencode/agents/`（含 `leader.md`、`researcher.md`、`advisor-a.md`、`advisor-b.md`、`reviewer.md`）。缺了就先下载。

**第 1 步：问清楚用户的 Key 情况**（对应 3.2 / 3.3）：
- 已经订阅了好几家，每家一个 Key？→ 情况 B。
- 只有一个 Key 能调多家模型（聚合平台）？→ 情况 A。
- 还没有任何 Key？→ 告诉用户有两条路：去某一家模型官网订阅，或者找一个聚合平台，一个 Key 调多家。拿到 Key 后再继续。不要替用户推荐具体平台以外的付费方案，也不要替用户注册。

**第 2 步：问清楚接口地址和可用模型。** 让用户从服务商的官方文档或平台的模型列表里，给出：接口地址（`baseURL`，兼容 OpenAI 的那个）和想用的模型名。**不要编造**接口地址和模型名，不确定就请用户去文档里复制。

**第 3 步：问清楚想怎么分工。** 先把默认阵容讲给用户听（主控 / 检索员 / 顾问 A / 顾问 B / 审阅员，见第二节），然后问：
- 想沿用默认分工，还是按他拥有的模型重新分配？
- 哪个模型当主控？哪个便宜快的当检索员和后台杂活？哪两个不同厂家的当顾问？谁来做最后审阅？
- 用户只有一两个模型也没关系：两个顾问可以绑同一个模型，只是少了“不同厂家互相挑错”的效果，要如实告诉用户。

**第 4 步：动手改。** 按 3.1~3.4 修改：
1. 重写 `opencode.json` 里的 `providers`，改顶部的 `model`、`small_model` 和 `commands.team.model`。
2. 逐个改 `.opencode/agents/*.md` 的 `model:` 行，前缀要和 `providers` 里的服务商 ID 一致，后面的模型代号要和 `models` 里的键一致。
3. 同步 `leader.md` 里的点将台表。
4. 新模型的 `variants` 先不写；角色文件里留着的 `#fast`、`#low`、`#high` 后缀，如果新模型没有对应 `variants`，要去掉。

**第 5 步：让用户自己填 Key。** 告诉用户 Key 要填在 `opencode.json` 的哪一行（给出服务商名称和行号或周围的字样），让用户自己粘贴、保存。**不要让用户把 Key 发在对话里，也不要在对话里复述 Key。**

**第 6 步：验证。** 让用户重启 OpenCode、重新打开文件夹，在模型选择器里应该能看到配置的所有模型；再让用户随便发一句话，确认主控能回复，并试一次“叫 xx 看一下”，确认顾问能被派出。出现 400、401 时按下面“常见问题”排查。

**第 7 步：收尾提醒。**
- 填过真实 Key 的 `opencode.json` 不要上传或分享。
- 用户想用某个 Skill 时，按第四节“做法一”追加 `allow`，不要直接删掉整段 `permissions`，除非用户明确接受 Token 增加。
- 以后想加模型，回到 3.1~3.4。
### 常见问题

- **报 400：** 多半是思考参数不被该模型接受（例如 GLM 不接受 `enable_thinking: false`）。去掉角色文件 `model:` 里的 `#` 后缀再试。
- **报 401：** Key 填错，或 Key 和接口地址不是同一家的。
- **模型选择器里看不到模型：** 检查 `opencode.json` 的 JSON 格式（逗号、引号、括号是否成对），以及是否已重启。
- **说“叫 xx 看一下”，主控没反应或派错人：** 没同步 3.4 的点将台表。

---

## 四、Skill 默认关了，想用怎么办

`opencode.json` 顶部有一段 `permissions`，把所有 Skill 都关了。原因是：OpenCode 会扫描本机装过的全局 Skill（`~/.agents/skills`、`~/.claude/skills`、`~/.config/opencode/skills` 等），把它们的描述塞进每次请求。装了上百个的话，每次对话都要白白多花两万多 Token。

想用的话有三种做法，**都只改 `opencode.json` 顶部这一段，改完重启 OpenCode**。

### 做法一：只开你要的几个（推荐）
在原来那条 `deny` **后面**追加 `allow`，`resource` 填 Skill 的名字（就是 `SKILL.md` 开头 `name:` 那一项，也通常是文件夹名）：

```json
"permissions": [
  { "action": "skill", "resource": "*", "effect": "deny" },
  { "action": "skill", "resource": "pdf", "effect": "allow" },
  { "action": "skill", "resource": "code-review-*", "effect": "allow" }
],
```

- `allow` 必须写在 `deny` 的后面，规则是后写的覆盖先写的，写在前面会被 `deny` 盖掉。
- `resource` 支持 `*` 通配，上面第二条会放开所有以 `code-review-` 开头的 Skill。
- 想知道本机有哪些 Skill、叫什么名字：看上面几个文件夹里每个子文件夹的 `SKILL.md`，或者直接问 OpenCode“我本机装了哪些 skill”（需要先放开一个，见做法三）。

### 做法二：全部放开
把整个 `permissions` 段删掉，或者把 `"effect": "deny"` 改成 `"allow"`。代价是上面说的底噪回来，Skill 越多越费。

### 做法三：只给这个项目放一个自己的 Skill
把 Skill 文件夹直接放进本项目的 `.opencode/skills/<名字>/SKILL.md`，再按做法一把它的名字加进 `allow`。别人下载你的项目时，这个 Skill 也会跟着走。

### 注意
- **只有主控 `leader` 能用 Skill。** 顾问、检索员、审阅员的角色文件里单独写了 `skill: deny`，这是故意的：它们是只读的独立顾问，不该被 Skill 带偏。
- 放开 Skill 后，如果觉得对话变慢变贵，先回头检查放开了几个。
- 这套 `allow` 写在 `deny` 之后的规则顺序，我只验证了 OpenCode 能正确解析并按这个顺序排好，没有在真实对话里逐个测过每个 Skill 的触发。如果你按做法一加了 `allow` 但 Skill 仍然不出现，先改用做法二确认 Skill 本身能被加载，再回头查名字拼写。

---
## 五、设计要点

1. **一行配置减少底噪：** `opencode.json` 里的 `skill: deny` 能避免 OpenCode 把本机其他工具的全局技能描述塞进每次请求（作者实测单次输入从 26,012 Token 降到 4,888 Token，实际数值与本机装的技能数量有关）。想用某个 Skill 见第四节。
2. **大小文件分流：** 小材料直接让顾问读原文，避免转述失真；材料多时，先让低成本的 `researcher` 压成带行号的摘要，再交给旗舰顾问。
3. **顾问严格只读：** 所有子 Agent 都显式 `deny` 了 `edit / write / bash / task / skill`，只看、不改。
4. **独立审阅不传讨论过程：** `/review` 只传原始需求和文件路径，避免顾问被前文带偏。

---

## 六、目录结构

```text
my-agent-team/
├── opencode.json            # 服务商、接口地址、API Key、模型、思考档位、快捷命令（填写入口）
├── README.md
├── materials/               # 示例材料（简历和 JD），可删
└── .opencode/agents/
    ├── leader.md            # 主控（含点将台表，换模型要同步改）
    ├── researcher.md        # 检索员
    ├── advisor-a.md         # 顾问 A
    ├── advisor-b.md         # 顾问 B
    └── reviewer.md          # 审阅员
```
