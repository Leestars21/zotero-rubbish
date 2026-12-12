# 开发与贡献

中文 | [English](CONTRIBUTING.en.md)

本仓库包含一个 Skill 和本地阅读页面、批次记录工具。它通过现有 Zotero 集成读取和调整分类；本地脚本不会直接连接 Zotero 或修改数据库。

## 文件与职责

- `README.md`、`README.en.md`：面向使用者的安装、筛选、授权移动和恢复入口。
- `zotero-rubbish/SKILL.md`：AI 工作流程、范围与停止条件。
- `zotero-rubbish/references/`：证据记录、本地批次和 Zotero 操作细则。
- `zotero-rubbish/scripts/review.py`、`assets/review.html`：本地记录工具和阅读页面模板。
- `tests/`：虚构文库夹具与本地回归测试。

运行资料放在调用项目的 `.zotero-rubbish/` 中。`_local/` 用于本地开发材料，已被忽略；不得把真实文库、决定文件、PDF 或个人配置加入提交。

## 本地检查

Python 3.10+ 即可运行测试，不需要额外 Python 包：

```text
python -m unittest discover -s tests
```

测试使用虚构数据与临时目录，不访问真实 Zotero 文库。若已安装 Codex skill-creator，可用其 `scripts/quick_validate.py` 检查仓库内部的 `zotero-rubbish/` Skill 目录。GitHub Actions 运行本地回归测试。

修改文档时检查相对链接、锚点、图片引用和最终 Markdown 渲染，并同步双语 README。两种语言都实际查看桌面、窄屏及深浅主题；本地兼容预览与 GitHub 实页分别记录，未查看的场景保留为未验。修改阅读页面时，用虚构夹具检查桌面与窄屏布局、稳定编号、批量决定、阅读确认和导入导出；不要用真实文库做截图或示例。

## 预览公开示例

README 的评分和原分类来自 `tests/fixtures/sample-inventory.json`，人工判断及移动、恢复步骤是合成演示。维护示例时保持编号、分数、依据和原归属与夹具一致，不把合成判断写成真实操作回执。

在仓库根目录运行以下 PowerShell 命令，用同一公开夹具生成本地阅读页面：

```powershell
$ErrorActionPreference = 'Stop'
$previewProject = Join-Path ([System.IO.Path]::GetTempPath()) ('zotero-rubbish-preview-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $previewProject | Out-Null
python .\zotero-rubbish\scripts\review.py create --input .\tests\fixtures\sample-inventory.json --project $previewProject --run-id fictional-preview
$previewPage = Join-Path $previewProject '.zotero-rubbish\runs\fictional-preview\review.html'
Write-Output $previewPage
```

用浏览器打开打印的页面路径。页面初始判断为“未处理”，可搜索、标记和导出合成决定；这些操作只改本地文件。夹具里的 Zotero 链接使用虚构条目身份，不应打开它们验证真实文库。预览不连接 Zotero，也不执行移动或恢复；生成文件与截图留在临时目录，不加入 Git。

## 提交与反馈

先说明具体问题、触发步骤和预期行为。PR 保持范围清楚，说明最终变更与相关验证；文档优先更新已有入口，不附阶段总结、交接记录或重复报告。

操作范围、评分证据或恢复方式改变时，同步 Skill 与对应参考文档。保持“评分等待人工阅读”“导出决定不等于授权”“移动可核验和恢复”的边界；不能把虚构文库测试写成真实文库验证。

公开 Issue 和 PR 只包含脱敏信息。不要附真实画像、文献清单、密钥、决定文件、完整论文或 Zotero 数据库；涉及安全与隐私的问题先描述类型和位置，不公开原文。
