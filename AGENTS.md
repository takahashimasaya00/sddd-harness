# 対になるSkillsの同期ルール
以下のスキルは「ローカルファイル書き出し版」と「Azure DevOps連携版」で対になる関係にあるため、共通原則（Grilling手法、設計観点、JIT同期ルール、参照ガイドライン等）を更新・追加した際は、もう片方のスキルにも反映が必要か必ず確認・提案すること（I/Oやツール固有の差分を除き整合性を保つ）。

- `sddd-bootstrap` ⇔ `sddd-bootstrap-ado`
- `sddd-refinement` ⇔ `sddd-refinement-ado`
- `sddd-spec` ⇔ `sddd-spec-ado`
- `sddd-implement` ⇔ `sddd-implement-ado`
- `sddd-implement-step` ⇔ `sddd-implement-step-ado`
- `sddd-code-review` ⇔ `sddd-code-review-ado`
- `sddd-refactor-audit` ⇔ `sddd-refactor-audit-ado`
