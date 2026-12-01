# 微信公众号排版大师

一套独立构建的微信公众号文章排版 Skill，目标是把“Markdown → 好看”升级为“理解内容 → 决定版式 → 生成微信兼容 HTML → 预览 → 诊断 → 交付”。

## 目录

- `SKILL.md`：Skill 主说明与工作流
- `config.json`：主题、输出、预览和可选在线复制配置（版本 1.0.0）
- `scripts/typeset.py`：主排版引擎
- `themes/themes.json`：32 套内置主题
- `examples/sample.md`：功能示例

## 特点

- 本地优先预览，不强制上传文章
- 32 套成体系主题，不是简单换颜色
- 自动识别文章结构并进行保守整理
- 支持 callout / steps / dialogue / timeline / compare / quote / gallery
- 支持图片资源整理、链接、表格、代码、脚注
- 输出排版报告和风险等级
- 可切换 safe 模式，确保只改格式不改正文
- 原稿永不覆盖
- 可选自定义在线复制接口，不绑定固定第三方服务

## 快速开始

```bash
python3 scripts/typeset.py -i examples/sample.md -t auto -o ./wechat-output
```

生成：

```text
wechat-output/
├── article.wechat.html
├── article.preview.html
├── article.report.json
└── assets/
```

## 主题

内置 32 套风格，覆盖社论、科技、商业、人文、教程、资讯、品牌、生活方式、文化、自然、教育与东方审美等场景。新增主题包括 `rosewood-editorial`、`forest-journal`、`lavender-note`、`ceramic-blue`、`apricot-morning`、`midnight-tech`、`cocoa-lounge`、`olive-studio`、`porcelain-red`、`clear-sky`、`ink-minimal`、`sea-salt-morning`、`pine-smoke`、`nordic-studio`、`sunset-film`、`wine-reading`、`glacier-silver`、`berry-manual`、`sandalwood-atelier`、`film-diary`。

## 版本

当前版本：`1.0.0`。
