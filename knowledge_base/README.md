# 费孝通知识库

整理时间：2026-06-01T08:33:58+08:00

## 目录结构

- `distill_input/`：Nuwa 蒸馏入口，按 6 个 Agent 维度组织证据索引。
- `source_materials/`：已清洗正文源库，供蒸馏时回查原文。
- `source_materials/profile/`：百度百科清洗版、年表、作品索引。
- `source_materials/primary_books/`：已清洗的一手书籍文本，目前包含《乡土中国》。
- `source_materials/articles_speeches/`：费孝通文章、演讲、访谈等网页正文清洗版（36 篇）。
- `source_materials/reference_bios/`：官方或权威机构履历（3 篇）。
- `source_materials/representative_works/`：从数字书转换的代表作 Markdown，共 5 个整书/合集文件。
- `audit/`：语料清理、百度补缺和转换审计。

## 蒸馏入口

Nuwa 蒸馏请从 `distill_input/README.md` 开始。该目录不复制大段正文，而是把正文源库按“著作、对话、表达、他者视角、决策、时间线”重新编排成证据索引。

## 读取优先级

1. 蒸馏索引：`distill_input/*.md`。
2. 一手文本：`source_materials/primary_books/xiangtu_zhongguo.md`、`source_materials/representative_works/*.md`、`source_materials/articles_speeches/` 中费孝通本人文章与演讲。
3. 访谈与口述：`source_materials/articles_speeches/` 中访谈、演讲整理稿。
4. 事实索引：`source_materials/profile/` 和 `source_materials/reference_bios/`。

## 质量说明

- 网页正文已去除站点导航、公众号入口、热门专栏和相关新闻。
- 百度百科内容已整理为清洗版事实索引；不再保留 raw 导出，参考资料列表已从旧移动端爬取补齐至 1-112 条。
- 代表作来自 EPUB/PDF 数字文本转换，已替代低质量扫描 OCR；正式引用仍建议回查原始 EPUB/PDF。
