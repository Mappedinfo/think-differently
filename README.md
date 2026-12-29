# Think Differently

跨学科 · 跨领域 · 跨角色地思考的 skill。

遇到一个问题时：先看别的学科有没有更好的哲学思路或类似现象（类比迁移、结构映射、跨学科案例）；
分清**研究者**（研究一个方法是否有效、为什么生效）与**工程师**（探索一个方法是否可以更有效、如何更有效）；
理解**「板凳世界观」**——在什么领域，什么问题才算科学问题。每条有依据的判断都带 APA 第 7 版引用。

> 在线预览：<https://mappedinfo.github.io/think-series/think-differently/> · 系列站：<https://mappedinfo.github.io/think-series/>

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 入口：世界观、**招牌模板「跨学科三问」+ 类比映射表**、常见误区、常见做法、回答流程、引用规则、路由表 |
| `references/<主题>.md` | 10 个主题文件（见下） |
| `references/references.md` | 参考文献表（70 条，APA 第 7 版） |
| `references/source-notes.md` | 要点卡：短引用 → 主张转述 → 引用边界 |
| `references/sources.json` | 文献元数据快照（Crossref / DataCite / 手工核对） |
| `scripts/build_references.py` | 文献入库、生成与核对脚本 |

主题文件：`research-paradigms` · `analogy-and-transfer` · `cross-disciplinary-cases` · `researcher-vs-engineer` ·
`bench-worldview` · `disciplinary-styles` · `conceptual-tools` · `analogy-pitfalls` · `interdisciplinary-practice` · `role-switching`

## 使用

把本目录放到 ZCode 的 skill 目录（如 `~/.zcode/skills/think-differently/`）即可被自动发现；
也可以直接让 agent 读 `SKILL.md` 并按其中的路由表查阅 `references/`。

## 维护

文献表不手改。增删文献走 `scripts/build_references.py`：

```
python scripts/build_references.py search "…"     # Crossref 检索
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # 重新生成 references.md 与 source-notes.md
python scripts/build_references.py check          # 核对正文引用
```

## License

MIT
