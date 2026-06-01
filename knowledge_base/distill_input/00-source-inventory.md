# 00 Source Inventory

## 语料边界

已删除旧来源：

- `sources/article_corpus/`
- `sources/web_crawl/`

保留来源：

- 清洗正文：`../source_materials/`
- 书籍原件：`../../sources/books/`

蒸馏默认只读 `../source_materials/`；只有核对转换误差时才回到 `../../sources/books/`。

## 权重规则

| 权重 | 类型 | 用途 |
|---|---|---|
| A | 费孝通本人著作、文章、演讲、访谈 | 提炼心智模型、决策启发式、表达 DNA |
| B | 编者前言、访谈整理、权威机构正文 | 辅助解释思想演化和外部定位 |
| C | 百度百科清洗版、官方履历 | 事实校验、时间线、作品索引 |
| D | 审计记录、转换说明 | 判断语料可靠性，不参与思想提炼 |

## 核心源库

| 路径 | 类型 | 权重 | 蒸馏用途 |
|---|---|---|---|
| `../source_materials/primary_books/xiangtu_zhongguo.md` | 一手著作 | A | 乡土社会、差序格局、礼治秩序、无讼、长老统治 |
| `../source_materials/representative_works/selected_works_12_volumes.md` | 一手合集 | A | 早期到晚年代表作总库 |
| `../source_materials/representative_works/representative_works_xiangtu_jiangcun_gentry_bilingual.md` | 一手代表作/PDF | A | 《乡土中国》《江村经济》《中国士绅》双语术语核查 |
| `../source_materials/representative_works/good_society_and_meimei_yugong.md` | 一手文集 | A | 晚年美好社会、民族、文化自觉、学术反思 |
| `../source_materials/representative_works/globalization_and_cultural_consciousness.md` | 一手文集 | A | 全球化、文化自觉、跨文化秩序 |
| `../source_materials/representative_works/classic_works_four_books.md` | 一手随笔合集 | A/B | 美国观察、域外经验、人物随笔、文化随笔 |
| `../source_materials/articles_speeches/` | 文章/演讲/访谈 | A/B | 按主题定向补充 |
| `../source_materials/reference_bios/` | 权威履历 | B/C | 外部定位、成就、社会角色 |
| `../source_materials/profile/` | 事实索引 | C | 年表、作品索引、事实查缺 |

## 排除规则

- 不把百度百科正文作为思想框架主来源。
- 不把官方职位列表直接蒸馏成“思维模型”。
- 不从整书级文件中无差别抽取，要按 `index-by-concept.md` 定向读取。
- 不使用已删除的旧 HTML 来源。
