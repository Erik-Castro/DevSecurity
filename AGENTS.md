# AGENTS.md

## Repo reality
- Content-only repo: a PT-BR technical book series (Markdown). No package manifests, build/test/lint CI, or automated test runner (`openspec/testing-capabilities.md` confirms).
- Books live under `docs/<book-slug>/` (12 books currently). Common pattern: `00-prefacio.md`, numbered chapter files (`NN-*.md`), and `INDICE.md` (some books also use `11-indices-performance.md`-style chapter names; follow the existing book's naming).
- Generated/artifact areas: `epub/` (EPUBs/zip) and `docs/stylesheets|javascripts` assets. Do not hand-edit generated outputs unless the task is specifically about them.

## When adding or changing content
- Follow `CONTRIBUTING.md` + `openspec/config.yaml` (project-specific source of truth): prose in PT-BR; code identifiers/comments in English; no emojis; chapter minimum 800 lines (target ~2800-3900); include vulnerable + corrected code when showing security issues; document relevant CVEs/cases.
- Match the target book's existing conventions (tone, heading structure, filename/slug style). Front-matter is inconsistent across books (some `docs/*/INDICE.md`/prefaces have Jekyll YAML `layout/title`, older `docs/book/*` and some others do not) — copy the local pattern, don't normalize repo-wide.
- Preserve technical accuracy over style. Verify claims against code/config/docs in this repo; if docs conflict, trust executable/config sources (there are few here) and note/avoid speculative claims.

## Keep repo metadata in sync (drift has happened)
- When adding a book/chapter set, update/check: `README.md`, `docs/index.md`, `PROXIMOS-PROJETOS.md`, the book's `docs/<slug>/INDICE.md`, and `epub/` only if EPUBs are intentionally regenerated. These files have gone out of sync before (counts/structure); reconcile against the actual `docs/` tree.
- Existing instruction/spec context worth reading before non-trivial edits: `CONTRIBUTING.md`, `openspec/config.yaml`, `openspec/testing-capabilities.md`, `PROXIMOS-PROJETOS.md`.

## Scripts / gotchas
- `scripts/fix_liquid_syntax.py` is a Jekyll/Liquid helper, but it is stale: hardcoded root `/home/Projetos/DevSecurity` and a hardcoded 6-book `dirs` list. Do not run it as-is on this checkout; if used, update paths/coverage deliberately and review the diff (it rewrites files and may add front matter).
- No build command to "verify" prose changes. For Markdown/code-block edits, do a focused sanity check (render-sensitive Liquid braces `{{`/`{% %}` in code fences, broken links/filenames, chapter/index counts) rather than claiming tests passed.
- Repo is git-tracked (`master`, remote `origin`). Avoid destructive git/file operations; unrelated files/edits may be user work.
