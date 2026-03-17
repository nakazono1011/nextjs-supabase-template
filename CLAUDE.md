# ne-ec-mapper プロジェクトルール

## 開発コマンド

- `pnpm dev` - 開発サーバー起動
- `pnpm build` - プロダクションビルド
- `pnpm start` - ビルド済みアプリを起動
- `pnpm check` - フォーマット・リント・型チェックを一括実行
- `pnpm check:fix` - 上記を自動修正付きで実行
- `pnpm prepare` - Vite+ 設定の初期化（`pnpm install` 時に自動実行）

## スキル参照（トリガーとパス）

以下のスキルは、該当する参照トリガーに応じて参照すること。シンボル化一覧は [AGENTS.md](./AGENTS.md) を参照。

| スキル                      | 参照トリガー                                                         | 参照パス                                              |
| --------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------- |
| vite-plus                   | Vite+ の開発ワークフロー・CLI 操作、`vp` コマンドに関する質問        | `.cursor/rules/viteplus.mdc`                          |
| vercel-react-best-practices | React/Next.js のコンポーネント作成・リファクタ・パフォーマンス最適化 | `.agents/skills/vercel-react-best-practices/SKILL.md` |
| vercel-composition-patterns | compound components、boolean props の削減、再利用可能 API の設計     | `.agents/skills/vercel-composition-patterns/SKILL.md` |
| frontend-design             | Web コンポーネント・ページ・ランディングページ等の UI 構築           | `.agents/skills/frontend-design/SKILL.md`             |
| ui-ux-pro-max               | UI/UX 設計、デザインシステム、スタイル・レイアウト・アクセシビリティ | `.agents/skills/ui-ux-pro-max/SKILL.md`               |
| web-design-guidelines       | UI レビュー、アクセシビリティ確認、デザイン監査                      | `.agents/skills/web-design-guidelines/SKILL.md`       |
| find-skills                 | 「X のやり方は？」「X のスキルがある？」などスキル検索・導入         | `.agents/skills/find-skills/SKILL.md`                 |

---
