# Think Differently

A skill for thinking across disciplines, domains, and roles.

When you face a problem: first check whether another discipline has a better philosophical approach or an analogous
phenomenon (analogy transfer, structure-mapping, cross-disciplinary cases); distinguish **researchers** (studying
whether a method works and why it works) from **engineers** (exploring whether a method can work better and how);
understand the **"bench worldview"** (板凳世界观)—in a given field, what counts as a scientific question. Every
judgment that has grounds carries an APA 7th-edition citation.

> Online preview: <https://mappedinfo.github.io/think-series/think-differently/> · Series site: <https://mappedinfo.github.io/think-series/>

## Contents

| File | Description |
|---|---|
| `SKILL.md` | Entry point: worldview, **signature template "three cross-disciplinary questions" + analogy mapping table**, common misconceptions, common practices, answering workflow, citation rules, routing table |
| `references/<topic>.md` | 10 topic files (see below) |
| `references/references.md` | Reference list (70 entries, APA 7th edition) |
| `references/source-notes.md` | Source notes: short citation → paraphrase of the claim → citation boundary |
| `references/sources.json` | Bibliographic metadata snapshot (Crossref / DataCite / manual checks) |
| `scripts/build_references.py` | Script for adding references, generating and checking the list |

Topic files: `research-paradigms` · `analogy-and-transfer` · `cross-disciplinary-cases` · `researcher-vs-engineer` ·
`bench-worldview` · `disciplinary-styles` · `conceptual-tools` · `analogy-pitfalls` · `interdisciplinary-practice` · `role-switching`

## Usage

Place this directory in ZCode's skill directory (e.g. `~/.zcode/skills/think-differently/`) and it will be discovered
automatically; alternatively, ask the agent to read `SKILL.md` directly and follow its routing table to consult
`references/`.

## Maintenance

Do not edit the reference list by hand. Add or remove references through `scripts/build_references.py`:

```
python scripts/build_references.py search "…"     # search Crossref
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # regenerate references.md and source-notes.md
python scripts/build_references.py check          # verify in-text citations
```

## License

MIT
