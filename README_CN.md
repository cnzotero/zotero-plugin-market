# Zotero 插件市场｜一站下载文献下载、PDF 全文翻译、AI 辅助 340+ 插件

[![Zotero 7–10](https://img.shields.io/badge/Zotero-7--10-CC2936?style=flat-square&logo=zotero&logoColor=white)](https://www.zotero.org)
[![Release](https://img.shields.io/github/v/release/cnzotero/zotero-plugin-market?style=flat-square&color=2563eb)](https://github.com/cnzotero/zotero-plugin-market/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a?style=flat-square)](LICENSE)
[![插件商店](https://img.shields.io/badge/在线插件商店-zoterocn.org-0f172a?style=flat-square)](https://zoterocn.org/plugins)

[English](README.md) | **简体中文**

## 简介

**Zotero 中文社区插件市场**（`cnzotero/zotero-plugin-market` · [zoterocn.org](https://zoterocn.org)）汇聚全网 **340+ 款精选 Zotero 插件**，安装后可在 Zotero 内直接搜索、筛选并一键安装更新各类科研扩展，一站配齐**文献下载与知网抓取**、**PDF 全文双语翻译**、**AI 辅助精读与写作**、**期刊分区显示**及 **GB/T 7714 国标排版**。

## 两步安装

1. 下载最新版安装包：[`zotero-community.xpi`](https://github.com/cnzotero/zotero-plugin-market/releases/latest/download/zotero-community.xpi)（请勿下载源码压缩包）。
2. 打开 Zotero → 菜单栏「工具 → 插件」→ 点击右上角齿轮 →「从文件安装附加组件…」→ 选中刚下载的 `zotero-community.xpi` 即可完成安装。

## 使用方法

安装完成后，在 Zotero 主界面工具栏搜索框左侧点击「**插件市场**」图标，即可按用途分类、关键词或当前 Zotero 大版本筛选插件并一键安装更新。

## 核心特点

- **收录 340+ 款在架插件**：每日自动同步 [Zotero 中文社区插件商店（zoterocn.org/plugins）](https://zoterocn.org/plugins)，超期停更插件自动下架并公示原因。
- **默认按当前 Zotero 版本过滤**：只优先展示声明适配你本机 Zotero 版本的插件，避免装上不兼容旧版。
- **安装前逐条明示来源**：点击安装或更新前弹出确认框，明确展示插件名、版本号、作者 GitHub 仓库与 `.xpi` 原仓直链，不二次打包、不篡改。
- **一视同仁零推广位**：所有插件按统一公开规则排序筛选，无付费置顶、无推荐位。
- **零隐私采集**：不收集用户信息、不上传任何使用记录、不读取个人文献库。

## 常见 Zotero 插件方向速览

无论你需要找哪一类 **Zotero 插件**，安装本插件市场后均可按用途标签或 Zotero 7–10 兼容版本一键筛选，也可直接在网页版插件商店预览：

- **抓取与下载（知网 / 英文 OA 全文）**：中文文献抓取与题录补全、批量抓取知网论文排错与 CAJ 转 PDF 挂载（教程：[Zotero 下载知网论文指南](https://zoterocn.org/guides/zotero-download-papers-cnki) · [知网 CAJ 转 PDF 指南](https://zoterocn.org/guides/zotero-caj-to-pdf-guide)）
- **PDF 阅读、双语翻译与 AI 精读**：划词翻译、保留排版全文对照、阅读器样式美化与笔记增强
- **期刊分区、引用样式与笔记双链**：中科院/JCR 分区显示、GB/T 7714 中文国标样式、[Markdown / Obsidian 双链同步](https://zoterocn.org/plugins)
- **完整 340+ 款 Zotero 插件清单与排行**：[在线插件商店（zoterocn.org/plugins）](https://zoterocn.org/plugins) · [Zotero 插件排行榜（zoterocn.org/plugins/charts）](https://zoterocn.org/plugins/charts)

## 相关页面与讨论区

- 社区讨论与插件推荐反馈：[GitHub Discussions](https://github.com/cnzotero/zotero-plugin-market/discussions)
- 插件市场官方说明与图文教程：[zoterocn.org/plugin](https://zoterocn.org/plugin)
- 在线插件下载广场：[zoterocn.org/plugins](https://zoterocn.org/plugins)
- 插件排行榜（Awesome Zotero Plugins）：[zoterocn.org/plugins/charts](https://zoterocn.org/plugins/charts)
- Zotero 10 兼容插件清单：[zoterocn.org/compat/zotero-10](https://zoterocn.org/compat/zotero-10)
- 按本科 / 硕士 / 博士配插件：[zoterocn.org/packs](https://zoterocn.org/packs)
- 社区主仓库与文档：[cnzotero/zotero-community](https://github.com/cnzotero/zotero-community)

## 本地开发与校验

```bash
npm test       # 运行单元测试与安全规则检查
npm run build  # 构建可复现的 dist/zotero-community.xpi
```

## 开源许可

本插件基于 MIT 许可证开源，详见 [LICENSE](LICENSE)。
