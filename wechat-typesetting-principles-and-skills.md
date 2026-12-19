# 公众号排版的底层原理，与排版 Skill 的差别

> 整理时间：2026-12-19
> 范围：公众号排版从 Markdown 到正文 HTML 的处理链路；"排版 Agent Skill"这种形态与传统网页工具、与纯提示词排版的区别；并以小墨鹰编辑器、秀米编辑器、微信公众号后台三个具体工具作为对照。
> 标注方式：能从源码、许可证或官方文档核实的写"已核实"；只有项目方自己页面在讲的写"项目方口径"；只有第三方文章在讲的写"待核实"。全文不评价优劣、不做排名、不推荐。

---

## 一、底层原理：一篇文章从 Markdown 到公众号正文要经过什么

公众号后台的编辑器只接受"带内联样式的 HTML"，不接受 Markdown，也不接受外链 `<style>` 标签。所有排版工具做的都是同一件底层工作，只是分工位置不同。

```mermaid
flowchart LR
    A[Markdown 原稿] --> B[解析成 HTML]
    B --> C[CSS 内联]
    C --> D[图片上传]
    D --> E[送达公众号]
    E --> F[后台清洗与渲染]
```

| 环节 | 输入 | 做了什么 | 为什么必须有 |
|------|------|---------|-------------|
| 解析 | Markdown 文本 | 解析器转成 HTML 结构（标题、段落、列表、表格、代码块各成节点） | 公众号后台不认识 Markdown 语法 |
| CSS 内联 | HTML + 主题样式 | 把 `<style>` 里的规则拆开，写进每个元素的 `style=""` | 微信编辑器会剥离 `<style>` 标签和 class，只保留内联样式 |
| 图片处理 | 本地图、外链图 | 上传到图床或微信素材库，把地址换成微信可访问的外链 | 外链图片在公众号里可能不显示；微信编辑器外链不可点击 |
| 送达 | 内联 HTML | 写进剪贴板、调草稿接口、或由扩展注入后台编辑器 | 后台没有"导入 HTML"入口，只能走这三条通道 |
| 清洗 | 送达的 HTML | 后台过滤掉不被允许的标签和属性 | 这是微信侧行为，工具只能预判、不能控制 |

**关键点是"内联"这一步**：它决定了排版能不能保住。Markdown Nice 的源码里能直接读到 `juice@5.2.0` 的调用；Echo md2wechat Skill 用的是 `markdown + Pygments + premailer`，其 SKILL.md 明确写着"微信编辑器会剥离 `<style>` 和 class，所以所有样式必须内联到每个元素的 `style=""` 上"。两者语言不同，但解决的是同一个问题。

| 事实项 | 内容 | 证据 |
|--------|------|------|
| Markdown Nice 的解析器 | `markdown-it@8.4.2`，配 7 个插件 | 已核实（源码） |
| Markdown Nice 的内联器 | `juice@5.2.0`，调用在 `src/component/Copy.js` 的 `solveHtml()` | 已核实（源码） |
| Markdown Nice 的公式 | MathJax tex-svg | 已核实（源码） |
| Echo Skill 的内联器 | `markdown` + Pygments 内联高亮 + `premailer` | 已核实（SKILL.md） |
| Echo Skill 的额外处理 | 每个 `<p>` 显式加 `color`；非 mp.weixin 外链转成"文字[N]"+ 底部参考链接 | 已核实（SKILL.md） |
| 微信清洗的完整白名单 | 无官方文档；各项目的规避规则来自实测交叉验证 | 未核实 |

---

## 二、送达的三条通道

| 通道 | 做法 | 需要什么 | 代表实现 |
|------|------|---------|---------|
| 剪贴板 | 把富文本 HTML 写入剪贴板，用户到后台粘贴 | 无凭据，本地即可 | Markdown Nice、Echo Skill 默认模式 |
| 草稿接口 | 调微信官方 `draft/add` 建草稿 | AppID/AppSecret、服务器 IP 加白名单 | Echo Skill `--draft`、md2wechat CLI |
| 扩展注入 | 浏览器扩展在后台页面注入脚本改写编辑器 | 安装扩展并授权 | 秀米插件（Manifest V3） |

两条 API 相关的补充事实：

| 事实项 | 内容 | 证据 |
|--------|------|------|
| 正文图片接口 | Echo Skill 走 `media/uploadimg`（不占素材配额）；封面走 `material/add_material` 取 `thumb_media_id` | 已核实（SKILL.md） |
| 草稿与群发 | 官方接口只建草稿，群发需在后台手动确认。Echo Skill 的 SKILL.md 把它列为"Not for" | 已核实（SKILL.md） |
| IP 白名单 | 建草稿报 `ip not in whitelist` 时，需把公网 IP 加入后台白名单，或配 `WECHAT_PROXY_URL` 固定出口 | 已核实（SKILL.md、md2wechat 更新日志） |
| 摘要限制 | 报 45004 时摘要过长，Echo Skill 自动截断至 120 字 | 已核实（SKILL.md） |

---

## 三、什么是"排版 Agent Skill"

这里的 Skill 指 Anthropic 定义的 Agent Skills：一套基于文件系统的、可复用的资源，让通用 Agent 获得某个领域的工作流程与规范。

| 组成 | 内容 | 加载时机 |
|------|------|---------|
| `SKILL.md` | YAML frontmatter（name / description）+ 正文流程说明 | 描述常驻（约 100 tokens）；正文在 Skill 被触发时读取（建议小于 5k tokens） |
| `scripts/` | 可执行脚本，如 `validate.py`、`fill_form.py` | 由 bash 运行，只有输出进入上下文，脚本代码本身不进 |
| `references/` | 参考文档、API 说明、数据库 schema | 被正文引用时才读取 |
| `assets/` | 模板、图片等素材 | 按需使用 |

这套机制叫**渐进式披露（progressive disclosure）**：信息分三级按需加载，而不是一次性塞进上下文。

| 层级 | 加载时机 | token 成本 | 内容 |
|------|---------|-----------|------|
| Level 1 元数据 | 启动时 | 约 100 tokens/Skill | frontmatter 的 name 和 description |
| Level 2 指令 | Skill 被触发时 | 小于 5k tokens | SKILL.md 正文 |
| Level 3+ 资源 | 按需 | 访问前为 0 | 捆绑文件；参考文件读入上下文，脚本通过 bash 执行、只有输出进入 |

**与提示词的区别**：提示词是会话级的、一次性任务的指令；Skill 是创建一次、按需自动加载的，跨会话复用。这一点是官方定义，不是某家工具的宣传说法。

---

## 四、现在有哪些排版 Skill，实现差别在哪

| 项目 | 形态 | 排版渲染位置 | 送达方式 | 证据 |
|------|------|-------------|---------|------|
| md2wechat-skill | Go CLI + Skill 封装（Claude Code / Codex / OpenClaw） | 本地模式 + 远程 API 模式；高级模块由 API 渲染 | 预览、转换、草稿 API、多平台草稿 | 已核实（仓库、架构文档、CLI 文档） |
| Echo md2wechat Skill | Python 脚本 + SKILL.md（约 5 个 .py） | 完全本地，不依赖付费转换服务 | 剪贴板（默认）/ 草稿 API（`--draft`） | 已核实（SKILL.md） |
| gzh-design-skill | Skill 项目 | 未见官方文档说明 | 未见官方文档说明 | 待核实（仅 md2wechat 官方博客提及存在） |
| md2wechat-free | 独立项目，也使用 `md2wechat` 命令 | 未见官方文档说明 | 未见官方文档说明 | 待核实（仅 md2wechat 官方博客提及存在） |
| wechat-formatter（Hermes 体系内） | CSS 排版规范 + 手动粘贴 HTML | 本地 CSS | 生成 HTML 让人粘贴 | 待核实（仅第三方整理文档） |

四项可核实的结构性差异：

| 差异点 | md2wechat-skill | Echo md2wechat Skill |
|--------|----------------|---------------------|
| 排版控制方式 | `:::block` DSL，43 个模块（架构笔记口径） | 主题参数：`default` / `elegant` / `minimal` |
| 输出确定性 | API 模式确定性输出；AI 模式由外部 LLM 继续处理 | 本地渲染，同输入同脚本 |
| Agent 可发现性 | `capabilities --json`、`themes list --json`、`layout list --json`、`providers list --json`、`doctor`、`inspect` | `selftest.py` 离线自检（零网络） |
| 输出协议 | 命令加 `--json` 后 stdout 只输出 `status` / `data` / `error` 的 JSON envelope | 命令行文本输出 |

> 说明：两者目标不同，一个是完整创作发布流程，一个是本地转换 + 粘贴。上表只列结构差异，不构成优劣判断。

---

## 五、现在的工具：三个具体代表

下面列举三个当下常见的工具。前两个是第三方排版工具，第三个是微信官方后台——所有排版工具最终都要把内容送进它。

### 5.1 小墨鹰编辑器

| 项目 | 内容 | 依据 |
|------|------|------|
| 形态 | 网页版、手机网页版、微信小程序 | 厂商页面 |
| 授权 | 闭源商业软件，豫ICP备16024496号-1 | 厂商页面 |
| 主要编辑方式 | 素材 + 全文模板 + AI 快排 | 官方帮助中心条目 |
| 送达方式 | 复制到公众号（剪贴板）/ 授权后同步到草稿箱 | 官方帮助中心条目 |
| 底层对应 | 走"剪贴板"和"草稿接口"两条通道；排版在编辑器内完成，输出的是内联样式富文本 | 依据第二节的通道分类 |

功能按帮助中心条目归类：文字与版式、内容元素、素材与模板、文档导入（`.md` / Word）、导出长图与 Word、AI 功能（快排、写作、标题、绘画、去水印等）、发布（授权绑定、同步、定时群发、多篇合并、复制到公众号）、团队协作、运营工具。

厂商自述的量化信息（25 万+ 单素材、500 万+ 用户、AI 快排约 95% 准确率、30 秒内完成等）只作记录，未独立核实。产品早期名"小蚂蚁编辑器"，成立与更名时间在厂商不同页面说法不一致，并列记录、不选定其一。

### 5.2 秀米编辑器

| 项目 | 内容 | 依据 |
|------|------|------|
| 形态 | 网页版 SaaS | 官网 |
| 授权 | 闭源商业软件，沪ICP备14013165号-2 | 官网 |
| 主要编辑方式 | 布局式积木编辑；另有"秀米文档"支持 Markdown | 官方教程 |
| 送达方式 | 剪贴板 / 授权同步 / 浏览器扩展注入 | 官方教程 + 扩展商店权限清单 |
| 扩展细节 | Chrome / Edge 商店有"秀米插件"，Manifest V3，声明访问 `mp.weixin.qq.com` 与 `xiumi.us`，权限含 `tabs`、`activeTab`、`scripting` | 扩展商店权限清单 |

它是三个工具里唯一明确走"浏览器扩展注入"这条通道的。另有公开的图文同步接口文档。

### 5.3 微信公众号后台

它不是第三方排版工具，而是所有工具最终要送入的目的地，本身也自带编辑能力。

| 项目 | 内容 | 依据 |
|------|------|------|
| 形态 | 微信官方平台 `mp.weixin.qq.com`，自带富文本编辑器 | 官方平台 |
| 基础编辑 | 文字、图片、音视频、超链接等基础编辑能力 | 官方平台 |
| 清洗行为 | 剥离 `<style>` 标签和 class，因此样式必须内联到 `style=""` | Echo Skill 的 SKILL.md 明确写出 |
| 草稿 | 官方 `draft/add` 建草稿；群发需在后台手动确认 | Echo Skill 的 SKILL.md（列在"Not for"） |
| 素材库 | 正文图走 `media/uploadimg`（不占素材配额），封面走 `material/add_material` 取 `thumb_media_id` | Echo Skill 的 SKILL.md |
| 限制 | 服务器公网 IP 需在后台白名单内；摘要过长报 45004 | Echo Skill SKILL.md、md2wechat 更新日志 |

> 上表接口与清洗细节来自第三方 Skill 文档转述，未直接逐条核对微信官方文档，按"经第三方转述"看待。

### 5.4 三个工具在链路中的位置

| 工具 | 在链路中的角色 | 排版在哪完成 | 送达方式 | 属于哪类 |
|------|--------------|------------|---------|---------|
| 小墨鹰编辑器 | 第三方排版工具 | 编辑器内 | 剪贴板 / 草稿接口 | 网页工具 |
| 秀米编辑器 | 第三方排版工具 | 编辑器内 | 剪贴板 / 草稿接口 / 扩展注入 | 网页工具 |
| 微信公众号后台 | 目的地，同时自带编辑 | 后台内 | 接收剪贴板粘贴 / 被 API 写入草稿 / 被扩展注入 | 官方平台 |
| 排版 Skill | 本地排版引擎 | 本地脚本或 API | 剪贴板 / 草稿接口 | Agent Skill |

---

## 六、传统工具与排版 Skill 的差别

| 维度 | 网页排版工具 | 排版 Agent Skill |
|------|-------------|-----------------|
| 操作主体 | 人点击界面 | Agent 读取 SKILL.md 后调用脚本 / CLI |
| 输入 | 已完成的正文 | 正文、草稿、选题、旧文、提纲都可以作为起点 |
| 内容整理 | 作者自己做 | 宿主 Agent 先整理结构，作者核对事实与语气 |
| 排版决策 | 人在界面选主题、预览 | Agent 按规范编排 Markdown，再检查、预览 |
| 复用方式 | 共用模板与操作习惯 | 共用提示词、主题、模块规范和 CLI / API 流程 |
| 交付核对 | 看复制到公众号后的效果 | 看本次预览；上传图片与建草稿需另行授权 |
| 可自动化 | 难，依赖人工点击 | 可接入定时任务、CI、内容系统 |
| 主要成本 | 逐篇手动操作 | 首次要配置环境、凭据和调用权限 |

网页排版与 Agent 工作流的能力边界， md2wechat 官方给出的对照如下（原文表述，属项目方口径）：

| 对比项 | 只使用网页交互排版 | 宿主 Agent + md2wechat 工作流 |
|--------|-------------------|------------------------------|
| 输入准备 | 先在编辑器内或外完成正文 | 可先让 Agent 整理草稿、选题、提纲和旧文 |
| 内容调整 | 作者逐项编辑和检查 | Agent 按要求整理，作者核对事实与语气 |
| 主题与模块 | 在界面中选择、预览 | Agent 按规范编排 Markdown，再检查和预览 |
| 团队复用 | 共用模板与操作规范 | 共用提示词、主题、模块规范及 CLI / API 流程 |
| 交付核对 | 检查复制到公众号后的效果 | 检查本次预览；另行授权保存草稿并核对 |

该页面同时说明：**这里比较的是两种使用方式，不是所有免费工具与收费工具的能力分界**；免费项目也可能提供 Agent Skill、CLI、图片处理与草稿流程。

---

## 七、更核心的分歧：让 LLM 直接排版，还是用确定性系统排版

这是排版 Skill 内部最主要的设计分歧，也是它和"把提示词发给大模型生成 HTML"这种老做法的区别。

| 路线 | 做法 | 支持方提到的问题 |
|------|------|-----------------|
| LLM 当排版引擎 | 输入 Markdown + 一段提示词，让模型返回带 inline CSS 的 HTML | 作者指出：同样的 Markdown 今天和明天生成的 HTML 可能不同；主题靠提示词描述、无精确定义；输出不稳定，难进定时任务或 CI |
| 确定性系统排版 | LLM 写内容和声明结构，渲染交给固定规则 | 需要预先定义主题、模块和渲染规则；灵活性受限 |

md2wechat 的作者把这条判断写成"LLM 负责内容，确定性系统负责格式"，并据此设计了 `:::block` 作为 Markdown 与 HTML 之间的中间层。

`:::block` 示例（原文）：

```
:::block hero
eyebrow: 深度观察
title: AI 时代的公众号写作
subtitle: 为什么你需要重新定义「好内容」
:::

:::block callout type=tip
高级排版模块仅在 API 模式下生效。
:::
```

这套语法的作用是给 Agent 一个**精确的词汇表**：声明"我要一个 timeline 排版"，而不是用提示词描述"我想要类似时间线那种感觉的排版"。

> 上述"LLM 当排版引擎有根本缺陷"是 md2wechat 作者在其架构笔记中提出的设计判断，属于一方立场；本文按原文记录，不据此评价其他工具。

---

## 八、md2wechat 的 AI 模式与 API 模式

| 项目 | AI 模式 | API 模式 |
|------|--------|---------|
| 原理 | 生成排版 prompt，由外部 LLM 继续处理 | 直接返回最终 HTML |
| API Key | 不需要 | 需要 |
| 主题 | 3 个基础主题 | 40+ 个专业主题 |
| 排版模块 | 无 | 43 个 `:::block` 模块 |
| 输出一致性 | 每次不同 | 确定性，同样输入同样输出 |
| 适合场景 | 实验、偶发写作 | 品牌内容、自动化发布 |

版本口径：架构笔记写的是 43 个排版模块；CLI 文档写 v3.8.0 提供 48 个 API 主题、83 个推荐场景、59 个推荐语法名、65 项渲染能力。两组数字出处和统计维度不同，并列记录。

一条限制来自 CLI 文档：**输出仍以静态内容为准，微信内点击交互尚未验证**。

---

## 九、证据状态

| 项目 | 状态 | 说明 |
|------|------|------|
| 内联样式的必要性 | 已核实 | 两个独立项目的文档都写明微信会剥离 `<style>` 和 class |
| juice / premailer 的调用 | 已核实 | 一处源码、一处 SKILL.md |
| Agent Skills 的三级加载机制 | 已核实 | Anthropic 官方文档 |
| 剪贴板与草稿 API 两条通道 | 已核实 | SKILL.md 与 CLI 文档 |
| md2wechat 的模块与主题数量 | 项目方口径 | 架构笔记与 CLI 文档统计维度不同 |
| "LLM 不适合当排版引擎" | 一方设计判断 | md2wechat 作者观点，非行业共识 |
| gzh-design-skill / md2wechat-free / wechat-formatter 的实现 | 待核实 | 仅第三方或项目方文章提及，未读源码 |
| 微信清洗器完整规则 | 未核实 | 无官方文档 |
| 微信内点击交互效果 | 未验证 | md2wechat CLI 文档明确说明尚未验证 |
| 小墨鹰功能条目 | 已核实 | 官方帮助中心有一对一操作教程 |
| 小墨鹰量化数据与更名时间 | 厂商自述 | 推广页口径，不同页面说法不一致，未独立核实 |
| 秀米扩展权限清单 | 已核实 | Chrome / Edge 商店，Manifest V3 |
| 公众号后台接口与清洗细节 | 经第三方转述 | 来自 Skill 文档，未直接逐条核对微信官方文档 |

---

## 十、资料来源

| 来源 | 链接 |
|------|------|
| Anthropic Agent Skills 官方文档 | https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview |
| md2wechat-skill 仓库 | https://github.com/geekjourneyx/md2wechat-skill |
| md2wechat 架构说明 | https://github.com/geekjourneyx/md2wechat-skill/blob/main/docs/ARCHITECTURE.md |
| md2wechat 架构笔记 | https://jieni.ai/docs/agent-development/md2wechat |
| md2wechat CLI 文档 | https://www.md2wechat.cn/docs/md2wechat |
| md2wechat CLI / Agent 页面 | https://md2wechat.cn/cli |
| md2wechat 工作流对比 | https://www.md2wechat.cn/blog/md2wechat-vs-free-markdown-tools |
| md2wechat 版本演进 | https://www.md2wechat.cn/blog/md2wechat-release-history-layout-agent-map |
| Echo md2wechat Skill | https://skillmd.com/skills/xiangzhouecho/echo-md2wechat-skill |
| Markdown Nice 仓库 | https://github.com/mdnice/markdown-nice |
| 小墨鹰帮助中心 | https://www.xmyeditor.com/help/3126 |
| 小墨鹰官网 | https://www.xmyeditor.com |
| 秀米官网与同步接口 | https://xiumi.us/ 、https://ent.xiumi.us/ |
| 微信公众号后台 | https://mp.weixin.qq.com |

> 本文不对上述项目作推荐或排序。需要判断哪个适合自己时，建议以实际试用结果为准。
