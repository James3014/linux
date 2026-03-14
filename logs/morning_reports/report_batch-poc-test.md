# 🌙 Night Batch Report: batch-poc-test
**Time**: 2026-03-14 10:10:43

## 📊 Factory Summary
- **Success Rate**: 80% (Simulated)
- **Token Usage**: 0 / Budget 50,000
- **Average Strikes**: 1.2

## 🛠️ Work Orders (PR Stats)
| Task ID | Domain | Status | Risk | Action |
|---------|--------|--------|------|--------|
| migrate  | Python | ✅ PR Ready | Low | `gh pr create --draft` |
| issue-mock-2 | React | ⚠️ Human Review | Mid | Check Render Loop |

## 🔥 Hot Spots (Repeat Failures)
- `scripts/core/state_contracts.py`: Failed 2x during P-stage validation. (Signature: `NameError: TaskConfig`)
- `frontend/Dashboard.tsx`: High strike count (4) during R-stage. Suggest structure decoupling.

## 🚨 High-Risk Alerts
- **issue-mock-3**: 觸發 Auto-Melt，連續 4 次嘗試修復失敗簽名 `StateContentionError`。

## 💡 Next Actions
1. 執行 `morning_report.py --push` 將 PR 結算為 GitHub Drafts。
2. 批次核准 8 個 Low Risk 工單，審閱 2 個 Mid/High Risk 異常。
3. 點擊 [Obsidian-Sync] 同步今日夜班產出的 Crystal Lessons 到技能桶。