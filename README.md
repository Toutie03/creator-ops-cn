# creator-ops-cn

一个面向中文创作者的 Agent Skill，使用 ChatGPT、Codex 或 Hermes 可用的模型、网页、浏览器、文件和图片能力，完成账号定位、内容生产、公开研究、发布检查与数据复盘。

它适合小红书、抖音、公众号和朋友圈等中文内容场景，优先使用当前 Agent 环境已有的模型与工具能力，不要求额外的数据服务密钥或积分账户。

## 能做什么

- 账号定位、赛道判断与用户画像
- 选题、标题、封面文案、图文正文与口播脚本
- 对标账号研究与单条内容拆解
- 发布前检查与发布后数据复盘
- 商单 Brief 拆解与跨平台改写
- 内容知识库整理
- 封面、配图、海报和图文卡片生成

## 设计原则

- 优先交付可直接使用的结果，不让普通用户困在长问卷里。
- 在线研究必须注明来源、访问日期、已核验和未核验字段。
- 不编造粉丝数、互动数、评论、发布日期或内容表现。
- 不建设爬虫，不绕过登录、验证码、风控或付费墙。
- 不承诺爆款、涨粉或变现，不复刻其他创作者的具体表达。

## 安装到 Hermes

直接安装单个 Skill：

```bash
hermes skills install Toutie03/creator-ops-cn/skills/creator-ops-cn
```

或者把本仓库作为 Hermes tap 添加，再安装：

```bash
hermes skills tap add Toutie03/creator-ops-cn
hermes skills install Toutie03/creator-ops-cn/creator-ops-cn
```

安装后新开 Hermes 会话，或执行 `/reset`，再使用：

```text
/creator-ops-cn 帮我做 10 个面向 AI 新手的小红书选题。
```

## 安装到 Codex

先克隆仓库，再把实际 Skill 目录链接到 Codex：

```bash
git clone https://github.com/Toutie03/creator-ops-cn.git ~/creator-ops-cn
ln -s ~/creator-ops-cn/skills/creator-ops-cn ~/.codex/skills/creator-ops-cn
```

安装后新建一个 Codex 任务，通过 `$creator-ops-cn` 显式调用；支持隐式触发的环境也可以直接描述任务。

## 示例

```text
使用 $creator-ops-cn，帮我做 10 个面向 AI 新手的小红书选题。
```

```text
使用 $creator-ops-cn，分析这个抖音账号的定位、受众、内容主线和商业路径。
```

```text
使用 $creator-ops-cn，把这份草稿改成小红书图文、朋友圈和抖音口播稿。
```

```text
使用 $creator-ops-cn，根据这条内容的发布数据帮我复盘，并设计下一轮实验。
```

```text
使用 $creator-ops-cn，生成一张 3:4 的小红书封面。
```

## 在线研究的降级顺序

1. 读取用户已登录浏览器中的目标页面。
2. 无需登录或浏览器不可用时，使用公开网页搜索。
3. 仍无法取得时，请用户提供链接、截图、正文、后台截图或导出数据。
4. 在结果中明确写出无法核验的字段。

平台页面是否能够读取，取决于当前 Agent 环境提供的浏览器、网页工具和用户登录状态。本 Skill 不提供小红书或抖音的私有数据接口。

## 目录结构

```text
creator-ops-cn/
├── skills/
│   └── creator-ops-cn/
│       ├── SKILL.md
│       ├── agents/
│       │   └── openai.yaml
│       └── references/
│           ├── benchmark-breakdown.md
│           ├── brand-distribution-knowledge.md
│           ├── content-production.md
│           ├── publish-review.md
│           ├── research-evidence.md
│           ├── strategy-positioning.md
│           └── visual-generation.md
├── LICENSE
└── README.md
```

`SKILL.md` 负责识别并路由任务，详细工作流按需从 `references/` 读取，避免每次调用都占用大量上下文。

## 贡献

欢迎提交 Issue 或 Pull Request。新增工作流时，请保持以下原则：

- 优先补充可复用的判断与流程，不堆积通用常识。
- 详细内容放入 `references/`，保持 `SKILL.md` 简洁。
- 不提交账号凭据、API Key、用户隐私或未经授权的内容。
- 不把未经验证的平台数据写成确定事实。

## License

[MIT](LICENSE)
