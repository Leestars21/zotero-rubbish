# Zotero Rubbish

中文 | [English](README.en.md)

给 Zotero 文献安排阅读顺序，读后决定保留、暂缓，或移入可恢复的 **!Rubbish** 分类。

[开始使用](#开始使用) · [审阅示例](#审阅示例) · [安装](#安装) · [恢复](#本地结果与恢复) · [开发](CONTRIBUTING.md)

## 审阅示例

**合成演示。** 分数与原分类来自[公开虚构夹具](tests/fixtures/sample-inventory.json)，人工判断及移动、恢复步骤用于说明流程。

> 本次想学习非均匀材料的热传导数值方法，需要清楚的推导和可复现的例子。

- **保留 · R0002**：虚构文献 B，有限体积方法。适配分 **5/5**，摘要给出相关方法推导和复现例子。
- **暂缓 · R0003**：虚构文献 C，待补摘要的材料方法。**待补证据**，只有题目，尚不足以判断适配程度。
- **拟移入 · R0001**：虚构文献 A，食品包装市场调查。适配分 **1/5**，摘要与本次问题关联较低；演示中的读者已阅读并确认不适合。

**执行预览：** R0001 从「示例主题」和「其他主题」移出，加入 !Rubbish；原条目、PDF、笔记和批注保留。

**恢复预览：** 补回这两个原分类，再移除本流程新增的 !Rubbish 归属；保留后来新增的其他归属。

可以[在本地生成同一夹具的阅读页面](CONTRIBUTING.md#预览公开示例)。本例未执行真实文库操作。

## 开始使用

1. [安装 Skill](#安装)，准备 Zotero Desktop、现有 Zotero 集成、Python 3.10+ 和现代浏览器。本地工具只用 Python 标准库。
2. 告诉 AI 本次研究方向、问题、学习背景和筛选范围（整个文库或某个分类），默认包含子分类。把结果保存在当前项目。
3. 打开生成的 `review.html`，选择并阅读文献，标记保留、暂缓或移入，导出决定后回到 AI 核对预览。

首次请求可以直接使用：

```text
使用 $zotero-rubbish。
我是刚开始学习非均匀材料热传导的研究生，想学习数值方法。
我了解基础微分方程和数值计算，
希望文献提供清楚的方法推导与复现例子。
本次筛选「热传导」分类，包含子分类，结果保存在当前项目。
评分后请等待我选择和阅读文献。
```

评分依据本次研究画像和可读摘要或正文，附理由与来源定位；优先复用已有可用 MinerU 解析。
缺少 Zotero 摘要时仍可使用已解析的摘要或正文，证据不足则标为待补。
**分数只安排阅读，不自动移动，也不衡量文献质量。** 暂时看不懂的文献可选“暂缓”。

现有集成需要能读取文献、查询归属、创建分类和调整归属，优先使用 llm-for-zotero MCP。
仅能读取的连接无法完成移动。**真实文库移动尚未实测**；现有验证覆盖虚构文库流程、本地记录和浏览器页面。
实际运行会重新核实连接、工具能力与条目状态；连接不可用时保留进度并说明未完成的步骤。

## 安装

### 让 Codex 安装

把下面这句话交给 Codex：

```text
请从 https://github.com/Leestars21/zotero-rubbish 安装仓库内部的
zotero-rubbish Skill 到我的用户级 skills 目录。
先检查同名安装，保留已有内容，并验证安装目录中能直接找到 SKILL.md。
```

### 手动安装

下载或克隆项目，将仓库内部的 `zotero-rubbish/` 文件夹复制到
`$HOME/.codex/skills/`（Windows 为 `%USERPROFILE%\.codex\skills\`）。
实际技能文件夹中应能直接看到 `SKILL.md`。

Windows PowerShell 示例，在尚未安装同名技能时执行：

```powershell
$ErrorActionPreference = 'Stop'
git clone https://github.com/Leestars21/zotero-rubbish
$skillTarget = Join-Path $env:USERPROFILE '.codex\skills\zotero-rubbish'
if (Test-Path -LiteralPath $skillTarget) { throw 'Skill folder already exists.' }
Copy-Item -LiteralPath '.\zotero-rubbish\zotero-rubbish' -Destination $skillTarget -Recurse
```

安装完成后新开一个 Codex 会话，检查 `$zotero-rubbish` 是否可用。
安装目录应直接包含 `SKILL.md`，不要复制整个外层仓库。

## 阅读、保存与执行

页面可以搜索、排序和批量标记，稳定编号便于后续核对；链接可打开 Zotero 条目或 PDF。
对拟移入的文献确认已经阅读，再统一导出决定。分次阅读时先导出进度，下次导入继续；
关闭页面前需要保存，页面不依赖自动保存，也不需要常驻服务。

导出只保存判断，**不授予执行权限**。回到 AI 后先核对具体预览：

```text
继续批次 <批次ID>，我确认沿用该批次的研究画像。
我已经导出人工决定，请先核对并列出移动预览。
```

默认移出选中文献的**全部原分类**，包括筛选范围以外的归属，使其最终只属于 !Rubbish。
如希望保留某些归属，请在执行前说明。核对后明确要求执行：

```text
按该批次已阅读确认的决定执行，把标为移入的文献从全部原分类移入 !Rubbish。
```

已有明确指令授权本批次具体移动时，会展示预览并继续，无需重复确认。

## 本地结果与恢复

结果放在调用项目的 `.zotero-rubbish/runs/<批次ID>/`，包括研究画像与
评分、阅读页面、人工决定、操作预览和可恢复的分类记录。操作后生成
`Rubbish/操作记录.md`；未知或部分完成的状态会单独列出。

移动前保存全部原归属，操作后重新查询核实。超时先核查再续办，不重复
盲目移动。恢复时先补回原分类，再移除本流程新增的 !Rubbish 归属；保留
用户后来增加的其他归属。原分类已不存在时，需要你决定恢复目标。

```text
使用 $zotero-rubbish，继续批次 <批次ID>，确认沿用已保存的画像。
请把 R0001 恢复到记录中的原分类，保留后来新增的其他归属。
```

本地结果带有 Git 忽略规则，不属于公开仓库内容。分享反馈时不要提交
真实研究画像、文献清单、决定文件、完整 PDF 或 Zotero 数据库。

本地页面与记录工具只使用 Python 标准库，生成页面不加载外部资源。AI 读取
文献的范围和传输方式取决于所用客户端及 Zotero 集成。

## 文档与反馈

- [本地批次、评分证据与续办](zotero-rubbish/references/local-workflow.md)
- [Zotero 移动、核验与恢复](zotero-rubbish/references/zotero-operations.md)
- [开发、测试与贡献](CONTRIBUTING.md)

发现问题或有改进建议，欢迎在
[Issues](https://github.com/Leestars21/zotero-rubbish/issues) 反馈或提交 PR。
请提供操作系统、AI 客户端、Zotero 集成、操作阶段、报错和期望行为，
使用虚构或脱敏示例，不提供密钥、私人文库和完整论文附件。

## License

MIT License，见 [LICENSE](LICENSE)。
