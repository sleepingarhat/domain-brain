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
updated: 2026-12-29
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
- 2026-12-14 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:aa63650db554
- 2026-12-16 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:b7cf4b63c411
- 2026-12-16 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:b9b021ff61b1
- 2026-12-17 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/frozen-racing-api.md @0a74f9ef · hash:a49ba91a5805
- 2026-12-18 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:037274cc7e94
- 2026-12-19 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:c0d764a3dc76
- 2026-12-19 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:b1ab80e6ef14
- 2026-12-20 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:dd7a055571e8
- 2026-12-20 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/routes/membership.tsx @0a74f9ef · hash:2627c53393c6
- 2026-12-20 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/routes/membership.tsx @0a74f9ef · hash:169fe3128e6a
- 2026-12-21 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:2104c4cf2d56
- 2026-12-21 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:d1665a55721b
- 2026-12-22 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:fc07a3e40f13
- 2026-12-22 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:e6acc4ead997
- 2026-12-23 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/MODEL.md @90d2a9d4 · hash:061fac742c8c
- 2026-12-23 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/ELO.md @90d2a9d4 · hash:f0e573905071
- 2026-12-23 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/backend/docs/PREDICTION_LOCK.md @90d2a9d4 · hash:2988142525a6
- 2026-12-23 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/backend/docs/ARCHITECTURE_AND_PAPERS.md @90d2a9d4 · hash:95fd0a7ea98a
- 2026-12-23 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/docs/freeze-auto-recovery-2026-10-18.md @90d2a9d4 · hash:ac1beaa95012
- 2026-12-24 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:a4d1fa74a198
- 2026-12-24 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:a76b28c392d0
- 2026-12-26 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:aefe686a0cf3
- 2026-12-26 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/(git log) · hash:f7b13510883e
- 2026-12-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:1f63510c4f54
- 2026-12-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/backend/README.md @44ed66cf · hash:8ccf44fff520
- 2026-12-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:024f8ba06c7f
- 2026-12-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/README.md @0a74f9ef · hash:eef9bb2aebe3
- 2026-12-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/reviews/repository-consistency-2026-10-24.md @0a74f9ef · hash:54c250aa2b57
- 2026-12-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/lib/freeStage.ts @0a74f9ef · hash:0bdbaf59d03e
- 2026-12-27 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/src/lib/entitlement.ts @0a74f9ef · hash:809ab42b235d
- 2026-12-28 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @3c829495 · hash:44e059133831
- 2026-12-28 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @3c829495 · hash:891334f0bd4b
- 2026-12-28 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @3c829495 · hash:5c6aebf4b98a
- 2026-12-28 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @3c829495 · hash:233c6c38fe46
- 2026-12-28 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/README.md @3c829495 · hash:8a382398f328
- 2026-12-28 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-racing/(git log) · hash:3fa0e1ff11e7
- 2026-12-29 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @0a74f9ef · hash:3f74f3679921
- 2026-12-29 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @0a74f9ef · hash:bd032e2abded
- 2026-12-29 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @0a74f9ef · hash:de8eda15b160
- 2026-12-29 · tianxi-repos · 文件  — 文件更新 sleepingarhat/tianxi-web/docs/blueprint/tianxi-racing-blueprint-2026-10-13.md @0a74f9ef · hash:2cee07314659

## 矛盾

（未有）

## 來源

- https://github.com/sleepingarhat/tianxi-racing
- https://github.com/sleepingarhat/tianxi-web
- `ingestion/sources/tianxi-repos.yaml` · `connectors/github_docs.py`
- [[tianxi-repos]]
