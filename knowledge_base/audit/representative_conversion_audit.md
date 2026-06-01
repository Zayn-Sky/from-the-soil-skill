# 代表作转换审计

- 转换时间：2026-05-31T22:50:00+08:00
- 来源目录：`sources/books/dai_biao_zuo/`
- 输出目录：`knowledge_base/source_materials/representative_works/`
- 结论：已放弃低质量扫描 OCR 的 `04_wenji/`，改用代表作数字书转换结果作为正式知识库语料。

## 转换结果

| 输出文件 | 来源格式 | 转换工具 | 质量 |
|---|---|---|---|
| `source_materials/representative_works/globalization_and_cultural_consciousness.md` | EPUB | `pandoc` | 数字文本，主体可读 |
| `source_materials/representative_works/good_society_and_meimei_yugong.md` | EPUB | `pandoc` | 数字文本，主体可读 |
| `source_materials/representative_works/representative_works_xiangtu_jiangcun_gentry_bilingual.md` | PDF | `pdftotext` | 嵌入文本，非 OCR；保留部分 PDF 换行 |
| `source_materials/representative_works/selected_works_12_volumes.md` | EPUB | `pandoc` | 数字文本，主体可读；原书个别方框字符按原版保留 |
| `source_materials/representative_works/classic_works_four_books.md` | EPUB | `pandoc` | 数字文本，主体可读 |

## 清洗动作

- 移除了大部分 EPUB 封面图片、`img`、`svg`、`span`、`div`、内部锚点和电子书阅读器结构。
- 移除了《费孝通经典作品四部》中由 EPUB 目录压缩形成的 `版权信息...> >...` 长行。
- 移除了《费孝通经典作品四部》尾部重复生成的 `Table of Contents` 目录块。
- 将残留的 EPUB 内部脚注链接 `#index_split_...#filepos...` 清理为普通脚注编号，保留原注释文字。
- 移除了代表作正文中的出版页元数据，包括版权声明、CIP、ISBN、印刷发行和责任编辑等信息。
- 移除了 PDF 页码和分页符。
- 统一 Markdown 为 LF 换行，去除行尾空白和零宽字符。
- 删除了 `knowledge_base/04_wenji/` 低质量 OCR Markdown；正式知识库不再引用扫描版文集 OCR。
- 删除了不再需要保留的百度百科原始导出文本，百度百科内容以 `source_materials/profile/` 下清洗版和结构化索引为准。

## 已知限制

- `representative_works_xiangtu_jiangcun_gentry_bilingual.md` 来自 PDF 嵌入文本，仍有出版物原始换行，不适合逐句直接引用。
- `selected_works_12_volumes.md` 中有极少量方框字符；上下文显示其中一处为原书说明“如上方框同原版纸书”，另一处为石牌文字转录中的无法映射字符，未判定为转换乱码。
- 这些文件是整书级 Markdown。若用于 Nuwa 蒸馏，建议下一步建立 `distill_input/` 或按单篇文章拆分索引。

## 复核记录

- 复核时间：2026-06-01T00:34:21+08:00
- 复核范围：`source_materials/representative_works/*.md` 全部 5 个转换文件。
- 复核方式：全文扫描乱码、HTML/图片残留、EPUB 内部链接、阅读器目录残留和 source 路径；抽查各文件开头、主体段落和结尾。
- 复核结论：未发现明显乱码、句序错乱或逻辑断裂；保留的方框字符属于原书转录限制，不按转换错误处理。
