---
title: "百度百科与已抓取语料缺口对照"
source_note: "compares cleaned Baidu Baike snapshot against local crawl sources; raw export removed after curation"
compared_against: "legacy web crawl and article corpus; both removed after cleaned corpus was curated"
generated_at: "2026-05-31T18:21:35+08:00"
---

# 百度百科与已抓取语料缺口对照

## 对照结论

百度百科清洗版是当前项目内最完整的百度百科正文快照，正文体量约 83 KB；历史移动端爬取曾覆盖完整参考资料 1-112 条，但正文缺少新近扩展的理论、年表、作品、社会任职和后世纪念细节。旧网页抓取和文章 HTML 归档已在清洗版固化后删除。

已处理方式：以整理后的百度百科清洗文本补齐正文、年表、作品索引；以旧移动端爬取补齐 1-112 条参考资料。

## 已补充内容

| 主题 | 旧爬取覆盖 | 已补充位置 |
|---|---|---|
| 完整生平与履历年表 | 移动端正文压缩，桌面爬取失败 | `baidu_baike_clean.md`、`timeline_from_baidu.md` |
| 学术理论二级综述 | 缺少“治学四勤”“五脏六腑”等新扩展项 | `baidu_baike_clean.md` |
| 作品目录与论文/书籍/译著/小说/散文分类 | 旧爬取有参考资料，但正文条目不完整 | `works_from_baidu.md` |
| 社会任职、出席活动、奖项 | 旧爬取目录可见，正文覆盖不足 | `baidu_baike_clean.md`、`timeline_from_baidu.md` |
| 2024-2026 后世纪念更新 | 移动端缺少 2026 旧居闭馆正文，只保留参考资料 | `baidu_baike_clean.md`、`timeline_from_baidu.md` |
| 百度百科参考资料 1-112 条 | 移动端有完整列表，桌面 raw 只展开前 10 条 | `baidu_baike_clean.md` 的“参考资料” |

## 使用边界

百度百科适合作为事实索引和查缺补漏，不替代一手文本。蒸馏费孝通思想时，优先使用《乡土中国》、`source_materials/representative_works/` 代表作数字文本、费孝通本人文章、演讲和访谈。
