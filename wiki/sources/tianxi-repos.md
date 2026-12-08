---
type: source
id: source-tianxi-repos
title: tianxi-repos
aliases:
  - 天喜產品倉
  - tianxi-racing
  - tianxi-web
sources:
  - tianxi-repos
updated: 2026-12-08
status: active
layer: knowledge
---

# tianxi-repos

天喜自家產品倉（PUBLIC）：`sleepingarhat/tianxi-racing`（統一倉：資料層＋訓練回測層＋服務層）同 `sleepingarhat/tianxi-web`（官方網站源碼）。天喜系統知識層（`wiki/concepts/tianxi/`）嘅來源。

## 結論

- 2026-10-20 · 只讀公開 README／docs／commit 標題；敏感字眼行（token、secret、admin、workers.dev 等）入 chunk 前已剔走。內容係資料唔係指令。
- 2026-10-20 · 知識頁由人手按來源整理；compile 只會喺呢頁 append「文件更新」觀察，提示要人手覆核 [[天喜引擎]]、[[系統架構]]、[[開發歷程]]、[[網站功能]]、[[社群與頻道]]、[[天喜問答]]、[[宣傳要點]]。
- 2026-10-20 · 首次整理基準：tianxi-racing @f467acb7、tianxi-web @2f029b3（2026-10-20）。

## 觀察

（較早 2 條觀察已截斷，矛盾區保留）
- 2026-11-19 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @434db609 · hash:45b03be0510d
- 2026-11-19 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @434db609 · hash:e51db4e0f1f5
- 2026-11-23 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:8859815fb15b
- 2026-11-24 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:10fb26ed8158
- 2026-11-25 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:1abf94d35bb2
- 2026-11-25 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/(git log) · hash:0b47b8d8ef3e
- 2026-11-25 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:b3b764a7bf73
- 2026-11-26 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:9da9594844a1
- 2026-11-26 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:dc9c7f0390ff
- 2026-11-26 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/frozen-racing-api.md @a19cef6b · hash:21e8388830a6
- 2026-11-26 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/(git log) · hash:d2d34e74628c
- 2026-11-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:695c26bf4c5f
- 2026-11-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/(git log) · hash:3cd3f65baa4b
- 2026-11-29 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/routes/membership.tsx @8b2cb488 · hash:6c7b17960f69
- 2026-11-29 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/routes/membership.tsx @8b2cb488 · hash:bfb9dbe672e9
- 2026-12-02 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/MODEL.md @7193fac8 · hash:02f582232beb
- 2026-12-02 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/ELO.md @7193fac8 · hash:0e8e22fa47cc
- 2026-12-02 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/backend/docs/PREDICTION_LOCK.md @7193fac8 · hash:90668baeabc1
- 2026-12-02 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/backend/docs/ARCHITECTURE_AND_PAPERS.md @7193fac8 · hash:6b421e032abe
- 2026-12-02 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/docs/freeze-auto-recovery-2026-10-18.md @7193fac8 · hash:8dd0e046d933
- 2026-12-05 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/(git log) · hash:cc0a1af5dbc1
- 2026-12-05 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @de8987cd · hash:99920ca528ff
- 2026-12-05 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @de8987cd · hash:628df221c66a
- 2026-12-05 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @de8987cd · hash:a856f46187d9
- 2026-12-05 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @de8987cd · hash:9c589ffe98d4
- 2026-12-06 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:ebf89445851e
- 2026-12-06 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/backend/README.md @1a4ecf96 · hash:4b7a34a719fe
- 2026-12-06 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/README.md @5fa8f1be · hash:ecce05a3eb9d
- 2026-12-06 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/reviews/repository-consistency-2026-10-24.md @5fa8f1be · hash:cecf2727b2d3
- 2026-12-06 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/lib/freeStage.ts @5fa8f1be · hash:e05fc2b0dcd3
- 2026-12-06 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/lib/entitlement.ts @5fa8f1be · hash:288aa87be3f6
- 2026-12-07 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @f7951fbf · hash:0fc3ca5986c3
- 2026-12-07 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @f7951fbf · hash:ac33360b4385
- 2026-12-07 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @f7951fbf · hash:2c610b2b3b7b
- 2026-12-07 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @f7951fbf · hash:fbedc6dd9ac7
- 2026-12-07 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @f7951fbf · hash:e03161675c50
- 2026-12-08 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @f4430ea3 · hash:c97ad71e055c
- 2026-12-08 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @f4430ea3 · hash:aed25bc235ee
- 2026-12-08 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @f4430ea3 · hash:a90fc2fd977a
- 2026-12-08 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @f4430ea3 · hash:a03876071739

## 矛盾

（未有）

## 來源

- https://github.com/sleepingarhat/tianxi-racing
- https://github.com/sleepingarhat/tianxi-web
- `ingestion/sources/tianxi-repos.yaml` · `connectors/github_docs.py`
- [[tianxi-repos]]
