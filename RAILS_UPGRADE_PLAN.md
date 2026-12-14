# Railsアップデート計画

作成日: 2026-12-11  
対象: `roulette-talk`

## 1. 目的と目標

Rails 7.2系・Ruby 3.4系から、サポート期間と依存関係の整合性を考慮して、RubyとRailsを段階的にアップデートする。

最終目標は、実施時点で公開されている最新安定版RubyとRails 8.1系の最新パッチ版とする。2026-12-11時点ではRuby 4.0.10、Rails 8.1.4.1が最新の安定版として確認できる。Ruby 4.1.0-preview2はプレビュー版のため採用しない。実施開始時には各最新パッチ版を再確認する。

Rails 8.1系は2026-10-10までバグ修正、2027-10-10までセキュリティ修正の対象であるため、Rails 8.0系ではなく8.1系を最終目標とする。

アップグレード完了後、このファイルは削除する。

## 2. 現状調査

| 項目 | 現状 |
| --- | --- |
| Ruby | 3.4.7（`.ruby-version`、`Gemfile`、`Dockerfile`で指定） |
| Rails | 7.2.3.2（`Gemfile`、`Gemfile.lock`） |
| Railsの設定デフォルト | `config.load_defaults 7.2` |
| DB | PostgreSQL（CIはPostgreSQL 13） |
| テスト | RSpec、Capybara、Selenium、システムスペックあり |
| ビュー | Slim / `slim-rails` |
| UI | Hotwire（Turbo、Stimulus）、ViewComponent |
| アセット | Sprockets、cssbundling-rails、jsbundling-rails、Tailwind、esbuild |
| 本番実行 | Docker、Puma、Fly.io（`fly.toml`） |
| CI | GitHub Actionsのlint/testジョブ |
| Bundler | 2.4.18 |

### 事前に解消する差異・確認事項

- `README.md`のRails表記は7.2.2.2だが、実際の`Gemfile`と`Gemfile.lock`は7.2.3.2。READMEを7.2.3.2へ修正する。
- CIは`.nvmrc`を参照しており、現状の指定値は24.14.0。実行環境ではNode.js 24.21.0が選択されていたため、CI・`.nvmrc`・Dockerfile（Node.js 24.14.0）のバージョンを一致させる。
- 現行のRSpec、Slim、ViewComponent、Turbo、Sprockets、css/jsbundling関連gemがRails 8.1に対応しているか、各gemのリリース情報と依存制約を確認する。
- Ruby 4.0.10候補でRails 8.1および全依存gemが動作するかを検証する。互換性問題がある場合は、Ruby 3.4系の最新パッチ版を暫定の実行基盤とし、Ruby 4.0対応を別フェーズで完了させる。
- Rails 8.1の新規アプリ生成物との差分を確認し、既存設定を上書きせず必要な設定だけ取り込む。

## 3. 進め方

Rails公式ガイドに従い、マイナー版を一度に飛ばさず、各段階でテストとデプロイ相当の検証を行う。

### フェーズ0: ベースラインの固定

1. 作業ブランチを作成する。
2. 現行版（Rails 7.2.3.2）で以下を実行し、結果を記録する。

   ```sh
   bundle check
   yarn install --frozen-lockfile
   yarn lint
   bundle exec slim-lint app/views/ -c config/.slim_lint.yml
   bundle exec rubocop
   bundle exec rails db:schema:load RAILS_ENV=test
   bundle exec rspec
   ```

3. 主要画面を手動確認する。
   - トップページ表示
   - ルーレット作成、編集、削除
   - 話す人・トークテーマの追加、編集、削除
   - ルーレット実行時のJavaScriptアニメーション
   - Turbo Streamによる更新
   - 404/422/500画面
4. 現行の`db/schema.rb`、アセット生成物、Dockerイメージ起動結果を保存する。
5. Railsのdeprecation warningをログから洗い出し、アップデート前に可能なものを解消する。

### フェーズ1: Ruby 3.4系の最新パッチへ更新

1. 実施時点のRuby 3.4系最新パッチ版を確認する。
2. `.ruby-version`、`Gemfile`の`ruby`指定、`Dockerfile`の`RUBY_VERSION`を同じバージョンへ更新する。
3. CIのRubyセットアップと本番用Dockerイメージで同じRubyが使われることを確認する。
4. Bundlerを必要なバージョンへ更新し、`Gemfile.lock`のRuby/Bundler情報を更新する。
5. lint、RSpec、アセットビルド、Dockerビルドを実行する。

### フェーズ2: Ruby 4.0系へ更新

1. 実施時点のRuby 4.0系最新パッチ版を確認する。4.1系プレビュー版は対象外とする。
2. `.ruby-version`、`Gemfile`、`Dockerfile`をRuby 4.0系へ更新する。
3. `bootsnap`、`pg`、`nokogiri`、`puma`、`debug`、RSpec、Rubocopなどネイティブ拡張またはRuby内部仕様の影響を受けやすいgemを確認する。
4. Rubyのwarning、非推奨API、キーワード引数・例外・標準ライブラリ変更による失敗を修正する。
5. lint、RSpec、アセットビルド、Dockerビルドを実行する。
6. Ruby 4.0で依存gemが解決できない場合は、Ruby 3.4系最新パッチを短期的な暫定版としてRails更新を進め、互換版のリリース後にRuby 4.0へ移行する。

### フェーズ3: Rails 7.2系の最新パッチへ更新

1. 実施時点のRails 7.2系最新パッチ版を確認する。
2. `Gemfile`のRails固定値を更新し、`bundle update rails --conservative`相当でRails一式を更新する。
3. `Gemfile.lock`を更新する。
4. `config.load_defaults 7.2`はこの段階では維持する。
5. lint、RSpec、システムスペック、アセットビルド、Dockerビルドを実行する。
6. 問題があれば次のフェーズへ進まず、この段階で修正する。

### フェーズ4: Rails 8.0系へ更新

1. 実施時点のRails 8.0系最新パッチ版を確認する。
2. `Gemfile`のRailsを8.0系へ更新し、Rails関連gemを同時に更新する。
3. Rails公式のアップグレードガイドと8.0リリースノートを確認する。
4. `bin/rails app:update`は差分を確認しながら必要なファイルだけ適用する。特に以下を重点確認する。
   - `config/boot.rb`
   - `config/application.rb`
   - `config/environments/*.rb`
   - `config/initializers/*`
   - `bin/`配下
   - `Dockerfile`
5. 新しいデフォルト設定の導入は、挙動を確認したうえで個別に適用する。`config.load_defaults 8.0`への変更は、互換性確認後に別コミットで行う。
6. アセット、Turbo/Stimulus、Slim、ViewComponent、Active Recordの警告・失敗を修正する。
7. CI、本番相当のDocker起動、Fly.ioのstaging相当環境で検証する。

### フェーズ5: Rails 8.1系へ更新

1. 実施時点のRails 8.1系最新パッチ版を確認する。
2. `Gemfile`のRailsを8.1系へ更新し、`Gemfile.lock`を更新する。
3. 8.1のアップグレードガイドとリリースノートを確認する。
4. `config.load_defaults 8.1`への変更を別コミットで行う。
5. `schema.rb`の差分を確認する。Rails 8.1ではテーブル列の並びがアルファベット順に整理されるため、意味のない差分と実際のスキーマ変更を区別する。
6. 依存gemの互換性問題を解消する。
7. CI、Docker、staging相当環境、本番デプロイ手順を再確認する。

## 4. 重点確認ポイント

### Rails設定・起動

- `config.load_defaults`変更によるCookie、JSON、Active Job、Active Record、Active Supportの挙動差分。
- `config/initializers/content_security_policy.rb`、`permissions_policy.rb`、`assets.rb`の初期化エラー。
- Zeitwerkによるautoload/eager loadエラー。`bin/rails zeitwerk:check`を実行する。
- Bootsnapの再コンパイルとDockerイメージ内でのキャッシュ生成。

### DB・データ

- `db:schema:load`、`db:prepare`、既存migrationの実行。
- PostgreSQL上でのモデルのCRUD、validation、index、transaction。
- 本番データを使わないstaging相当環境で、デプロイ時の`./bin/rails db:prepare`を検証する。
- `schema.rb`の意図しない変更やmigrationの追加がないこと。

### View・Hotwire・JavaScript

- Slimテンプレートのレンダリング。
- ViewComponentのpreviewとRSpec。
- Turbo Streamのcreate/update/destroyレスポンス。
- Stimulus controller、localStorage、ルーレットアニメーション。
- `yarn build`、`yarn build:css`、`yarn lint`。

### 配布・運用

- 本番用Dockerイメージのbuildと起動。
- `SECRET_KEY_BASE=DUMMY ./bin/rails assets:precompile`。
- Puma起動、ヘルスチェック、静的アセット配信。
- Fly.ioのrelease command（`./bin/rails db:prepare`）とrollback手順。
- Rails credentials、環境変数、ログ出力、エラーページ。

## 5. 検証コマンド

各フェーズで以下を実行し、すべて成功した状態を次のフェーズの開始条件とする。

```sh
bundle check
bundle exec rails about
bundle exec rails zeitwerk:check
yarn install --frozen-lockfile
yarn lint
yarn build
yarn build:css
bundle exec slim-lint app/views/ -c config/.slim_lint.yml
bundle exec rubocop
RAILS_ENV=test bundle exec rails db:schema:load
RAILS_ENV=test bundle exec rspec
docker build -t roulette-talk:rails-upgrade .
```

Docker起動後は、ブラウザまたはシステムスペックで主要導線を確認する。staging相当環境では、デプロイ前後のDB migration、トップページ、ルーレット操作、エラーログを確認する。

## 6. コミット分割案

1. `docs: fix current Rails and Ruby versions in README`
2. `chore: align Node.js version management`
3. `chore: update Ruby 3.4 to latest patch`
4. `chore: update Ruby to 4.0`
5. `chore: update Rails 7.2 to latest patch`
6. `chore: upgrade Rails to 8.0`
7. `chore: apply Rails 8.0 load defaults`
8. `chore: upgrade Rails to 8.1`
9. `chore: apply Rails 8.1 load defaults`
10. `test: expand regression coverage for upgrade-sensitive flows`

各コミットまたはPRで、`Gemfile`、`Gemfile.lock`、設定ファイル、schema差分、テスト結果を確認できる状態にする。

## 7. リスクと対応

| リスク | 兆候 | 対応 |
| --- | --- | --- |
| 依存gemがRails 8.1に未対応 | Bundlerの解決失敗、起動時エラー | gemの対応版へ更新。代替が必要ならフェーズを分ける |
| 新しいデフォルト設定で挙動が変わる | テスト失敗、画面・Turbo応答の差異 | `load_defaults`変更を単独コミットにし、設定を個別に切り戻せるようにする |
| schema差分が大きくなる | `db/schema.rb`の列順差分 | Rails 8.1の仕様による差分か確認し、実データ変更と分離する |
| アセットが本番で配信されない | CSS/JSの404、画面崩れ | Docker内のprecompileと`public/assets`、Sprockets設定を確認 |
| DB migrationで停止・失敗する | release command失敗 | stagingでバックアップ・復旧手順を確認し、migrationを小さく分割する |
| CIとローカルのNode.js差異 | JS build/lintのみ失敗 | `.nvmrc`を追加するか、CI設定をDockerfileと統一する |

## 8. 完了条件

- Ruby 4.0系の最新パッチ版とRails 8.1系の最新パッチ版でBundlerが解決し、`Gemfile.lock`が更新されている。
- `config.load_defaults 8.1`適用後も、RSpec・システムスペック・lint・JS/CSSビルドが成功する。
- Dockerイメージのbuildと起動が成功する。
- staging相当環境でmigration、主要画面、Turbo/Stimulus操作、アセット配信を確認済みである。
- 本番デプロイとrollbackの手順を確認済みである。
- READMEの動作環境と実際のRails/Ruby/Node.jsバージョンが一致している。
- 変更理由、既知の非互換、検証結果がPRに記録されている。

## 参考資料

- [Rails公式: Upgrading Ruby on Rails](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html)
- [Rails公式: Rails 8.0 Release Notes](https://guides.rubyonrails.org/8_0_release_notes.html)
- [Rails公式: Rails 8.1 Release Notes](https://guides.rubyonrails.org/8_1_release_notes.html)
- [Rails公式: Maintenance Policy](https://rubyonrails.org/maintenance)
- [Rails公式: Releases](https://contributors.rubyonrails.org/releases)
- [Ruby公式: Ruby Releases](https://www.ruby-lang.org/en/downloads/releases/)
