# Repository Guidelines

## プロジェクト構成
- ルート: `pyproject.toml`（PEP 621）。暫定エントリ `main.py`。将来的に `pipple/` 配下へ集約。
- ドキュメント: `docs/`（設計は `docs/concept.md`）。機能順は `todo.md` に定義。
- フロントエンド: `frontend/`（npm でパッケージ管理）。
- テスト: `tests/` に `test_*.py` を配置。

## パッケージ管理と開発環境（uv/.venv）
- uv を標準とし、仮想環境は `.venv` 固定。
  - 作成/有効化: `uv venv .venv && source .venv/bin/activate`
  - 依存導入: `uv pip install -e .`、開発系は `uv pip install ruff black pytest`
  - 実行/テスト: `uv run python main.py` / `uv run pytest -q`
- フロントエンドは npm を使用。
  - 初回: `cd frontend && npm install`
  - 開発/ビルド: `npm run dev` / `npm run build`

## ビルド・テスト・ローカル実行
- アプリ実行（暫定）: `python main.py` または `uv run python main.py`
- Lint/Format: `uv run ruff .` / `uv run black .`
- テスト: `uv run pytest -q`

## コーディング規約・命名
- Python: 型ヒント必須、戻り値型は明示。Black（88桁）、Ruff を推奨。
- 命名: `snake_case`（関数/変数/モジュール）、`PascalCase`（クラス）、`UPPER_SNAKE_CASE`（定数）。
- Docstring: 簡潔に振る舞い/引数/戻り値。公開 API は使用例を付与。

## 設計原則（単一責務・レイヤリング）
- 単一責務: 一つのクラス/モジュールは一つの役割に限定。メソッドは一つの目的に限定し、副作用は名前に表す。
- レイヤークラス採用: API(REST) → Application(Service) → Domain(Model) → Infrastructure(Repo/Gateway) の順に依存。上位→下位の一方向のみ、横断/循環禁止。
- 最小実装: 必要最小限のみ実装。指示されていない機能/変数/引数/設定は追加しない。未使用コードや早期最適化を避ける。
- 指示厳守: ユーザーから明示的に指示されたこと以外は実施しない。推測や先回りした実装は行わない。
- I/O 契約: パブリックな関数/メソッドは引数・戻り値・例外を明記（型/例外種）。境界層で例外を変換し、内部に漏らさない。
- 乖離防止: 実装前に設計書を更新し、ユーザー確認（合意）を取得。コードは設計と同期。差分が出たら必ず設計を先に直し、再度ユーザー確認を得る。

## テスト方針
- フレームワーク: `pytest`。小さく独立したユニットテストを `tests/` に追加。
- 失敗再現→修正→再テストを徹底。副作用はフィクスチャで隔離。

## フロントエンド単体テスト（TypeScript）
- 目的: フロントエンドのコンポーネント・ロジックの単体テスト。
- フレームワーク: Jest + React Testing Library（または Vitest）。
- 配置: `frontend/src/__tests__/` または各コンポーネント同階層に `*.test.ts(x)`。
- 実行: `npm test`（watch モード: `npm test -- --watch`）。
- カバレッジ: `npm test -- --coverage`。

## E2E テスト（Playwright - Python）
- 目的: UI と API を通した動作確認（D&D→接続→実行→保存/読込）。
- ツール: Playwright（Python）。ヘッドレス Chromium。
- 依存導入: `uv pip install playwright pytest`、ブラウザ: `python -m playwright install chromium`
- 実行: `uv run pytest -q tests/e2e`
- 例: `tests/e2e/test_mvp_flow.py` で「Manual Trigger」と「Console Log」を配置→接続→「実行」で `#status` が「実行完了」になることを確認。

## コミット/PR（日本語で受け答え）
- コミット: Conventional Commits 推奨（例: `feat(core): 実行エンジン追加`）。件名 ≤ 72 文字、本文で「なぜ/どう」。`Closes #123` で Issue 連携。
 - PR: 目的/変更点/テスト手順、UI はスクリーンショット。小さく分割し早めに出す。変更が触れるレイヤと責務を明記し、不要な追加がないかを自己確認。設計変更を含む場合は、事前にユーザー確認を得ること。

## 実装プロセス（各項目で必ず実施）
1. 設計書を `docs/` に作成（仕様/API/UI）。
2. 設計書間の矛盾がないか確認（整合性チェック）。変更が必要な場合はユーザー確認を取得してから更新。
3. 実装。
4. 対応テストを追加（`tests/`）。
5. 動作を確認、失敗テストを修正しグリーン化。
6. 設計文書に立ち返り、I/O・命名・挙動を再確認。
7. 設計文書の変更が必要か確認
8. 設計文書が更新必要な場合、ユーザーに確認して更新
8. これまでの変更点をユーザー確認
9. 確認が全てOKならgit add .し、コミット

備考: 実装順は必ず `todo.md` に明記し、各項目で 1–6 を反復。

## セキュリティ/設定メモ
- 秘密情報はコミットしない（`.env` は `.gitignore`）。将来の資格情報は環境変数で供給。
- 依存を追加したら `pyproject.toml` を更新し、再現手順を PR に記載。

