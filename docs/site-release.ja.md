# 所有リポジトリからのサイト公開

公開先: https://constillo.com、Worker `constillo-site`。`.github/site-release.json` が責務・version・domain・build root・出力を束縛する正本。中央管理repoのcheckoutやcredentialは不要。

## 通常の本番配備

1. 変更をPRでレビューし、必須チェック合格後に保護された `main` にマージする。
2. そのコミットへのpushで起動した `Site acceptance` の初回実行が成功すると、`Release site from successful main CI` が同じコミットから候補を生成する。通常経路にタグは不要。
3. 下記条件と既存の本番レビューを満たしたら、同じアーカイブを既存の本番Workerに配備する。本番ジョブの成功と対象コミット・アーカイブSHA-256・配信ファイルの受入結果を確認する。候補生成や配備ジョブのスキップは本番反映とみなさない。

## mainから配備する条件

- リポジトリ変数 `SITE_DEPLOY_ENABLED=true` と `SITE_AUTO_MAIN_DEPLOY_ENABLED=true` が必要。
- `main` には、バイパスを許可しないリポジトリルールセット、PR必須、`repository-policy` および `site (constillo)` の必須チェックが必要。
- `site-production-constillo` Environmentの配備ルールはブランチ `main` を明示的に許可する。既存タグ許可と必須レビューを維持する。Cloudflareの本番ドメインとWorkerの既存の紐付けを確認する。
- Environment secret `CLOUDFLARE_DEPLOY_TOKEN` は必要最小限の専用トークンとし、個人用の広い管理トークンを使わない。Workers Scripts Writeはアカウント単位で、単独Workerへの権限分離を保証しない。
- 配備結果が不明なときは公開メタデータ・配備履歴・受入記録を先に照合する。既存実行の再試行は同一版の照合用であり、初回配備を代替しない。

## タグによる例外公開

通常のmain配備とは別経路。別途承認された例外公開では、契約と同じ版のタグ `site/constillo/v<version>` の初回pushのみを使い、既存Environmentの必須レビューを維持する。既存のロールバック記録からの復旧は別操作とする。

成果物と受入記録は90日保存する。長期保存は正式な保管先を使う。

参考: [Cloudflare GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)、[GitHub Environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)。
