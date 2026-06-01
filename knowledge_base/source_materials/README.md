# 清洗正文源库

本目录保存已经清洗过、可追溯、可回查的费孝通语料。这里是源库，不是 Nuwa 的首选入口；蒸馏请先读 `../distill_input/README.md`。

## 目录

- `profile/`：百度百科清洗版、年表、作品索引。
- `primary_books/`：单本一手著作清洗版，目前包含《乡土中国》。
- `articles_speeches/`：费孝通文章、演讲、访谈等清洗版。
- `reference_bios/`：官方或权威机构履历。
- `representative_works/`：从代表作数字书转换的整书级 Markdown。

## 使用规则

- 蒸馏时先从 `../distill_input/` 判断要读哪些文件，再回到本目录核查原文。
- 一手文本优先于访谈整理，访谈整理优先于官方履历，百度百科只作事实索引和时间线校验。
- 整书级 Markdown 不建议直接全量喂给 Skill 生成流程，应按 `../distill_input/index-by-concept.md` 的概念索引定向抽取。
