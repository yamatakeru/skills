# リポジトリ概要

コーディングエージェント向けのスキルを開発・配布するリポジトリです。各スキルの用途と導入方法は [README.md](README.md)、リポジトリ全体の設計判断は [共通の ADR](docs/adr/) を参照してください。

## 共通の方針

- `skills/<スキル名>/` が配布単位です。インストール先にはリポジトリのほかのファイルがないため、実行に必要な指示や資料はスキル内にまとめます。人向けの詳細なガイドや設計資料は `docs/<スキル名>/` に記載します（[共通 ADR 0001](docs/adr/0001-independent-skills.md)）。
- `.agents/skills/` はこのリポジトリの開発用に導入した外部スキルです。出所は `skills-lock.json` で確認できます。`.claude/skills/` 内の各シンボリックリンクをコピーで置き換えないでください。
- マージ済みの ADR の決定内容は書き換えません。方針を変える場合は、該当する範囲の新しい ADR で以前の決定を更新します。既存の ADR のステータスや相互参照は更新できます。
- 文書のみの変更では、参照先や記載したコマンドが実装と一致することを確認し、`git diff --check` を実行します。全テストを実行する必要はありません。

## designing-agent-context

エージェントへの指示を作成・修正・レビューするときは、[SKILL.md](skills/designing-agent-context/SKILL.md) を参照してください。最新の公式ガイドを調査する条件と、調査結果を設計に反映する手順を説明しています。

このスキルは `SKILL.md` のみで構成されています。設計意図は [designing-agent-context の ADR](docs/designing-agent-context/adr/) を参照してください。

## Fusion

- 利用方法と実行要件は [Fusion ガイド](docs/fusion/README.md)、エージェント向けの実行手順は [SKILL.md](skills/fusion/SKILL.md) を参照してください。CLI は `skills/fusion/bin/`、公開 API は `skills/fusion/lib/protocol.ts`、テストは `skills/fusion/test/` にあります。
- 仕様・用語・設計を変更する場合は、[仕様](docs/fusion/spec.md)、[用語集](docs/fusion/glossary.md)、[ドメインモデル](docs/fusion/domain-model.md) と関連する [Fusion の ADR](docs/fusion/adr/) を確認してください。実機検証の手順は [runbook.md](docs/fusion/runbook.md) にあります。

### 変更時の制約

- Fusion はスキルのディレクトリ単体で動作するようにします。npm の実行時依存は追加せず、`@opencode/client` の import は型のみに限定します（ADR 0046）。
- `skills/fusion/schema/*.schema.json` は `skills/fusion/lib/types.ts` から生成します。契約型を変更したら、手作業でスキーマを編集せず、`bun run schema:fusion` で再生成して差分を確認してください。
- `.fusion-runs/` は引き続き Git の管理対象外とします。実行記録を判断の根拠にする場合は、ローカルの成果物だけに依存せず、結論と必要な証拠を ADR などに残してください。

### 呼び出し側のエージェント向けの文書

- `SKILL.md` には、利用場面、起動方法、渡すコンテキスト、レポートの解釈、守るべき条件、注意点、一部の処理が失敗した場合の対応を記載します。`details/` を読まなくても実行から最終回答まで完結できるようにします。実運用で判明した注意点は Gotchas に追記します。
- `details/` には、レポートの各項目・警告・エラーの意味や、呼び出し側が対応を判断するための詳細を記載します。各ファイルには、参照する条件を添えて `SKILL.md` から直接リンクします。
- 挙動を変更した場合は、呼び出し側の対応が変わるなら `SKILL.md` を、それ以外は影響する詳細資料・仕様・テストを更新します。呼び出し側に関係しない内部仕様は仕様書と ADR にのみ記載します。
- `SKILL.md` と `details/` には、ADR 番号、issue や PR へのリンク、リポジトリルート基準の相対パスを記載しません。本文にはバージョン範囲や移行経緯も記載しません。OpenCode の対応範囲は `lib/opencode-sdk-adapter.ts` の定数で定義し、`SKILL.md` の `compatibility` との一致をテストで確認します（[ADR 0052](docs/fusion/adr/0052-skill-md-parent-guide-progressive-disclosure.md)、[ADR 0055](docs/fusion/adr/0055-skill-docs-carry-only-caller-visible-content.md)）。

### コード変更時の検証

リポジトリルートで `bun install --frozen-lockfile` を実行して依存関係を導入します。関連するテストを先に実行し、作業完了前に `bun test` と `bun run typecheck:fusion` を実行します。

通常の検証では `FUSION_LIVE_TESTS` を未設定にします。`FUSION_LIVE_TESTS=1` のテストと実パネルの実行は、モデルの利用料金やクォータを消費する可能性があるため、通常のテストの代わりに無条件で実行しないでください。
