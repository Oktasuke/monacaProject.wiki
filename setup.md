# ローカル開発を整える
## ゴール
Atom + Git + Monaca LocalKit + Monacaデバッガーで開発できる状態を整える
## Atomを利用するメリット
  * 軽い
  * ブラウザベースなのでHTML、JS、CSSの開発に最適
  * HTML＋CSSのライブプレビューができるのでMonacaでの開発と相性がいい
  * プラグインを入れなくても高機能

## 手順
### Atomの準備
1. [Atomエディタ](https://atom.io/)のインストール
2. プラグインパッケージの追加
 * Atom > Preferences を選択
 * SettingsのInstallを選択して以下のパッケージをインストール
    1. [file-icons](https://atom.io/packages/file-icons)
      * ファイルの横にファイルアイコンをつけてくれる
    * [Term2](https://atom.io/packages/term2)
      * ターミナルをatomエディタ内で開いてくれる。gitを使うときに便利だが、日本語が入力できないことが難点。途中で使わなくなるかも
    * [Script](https://atom.io/packages/script)
      * atom上でScriptを実行してくれる
    * [highlight Tips](https://github.com/raccy/show-ideographic-space)
      * 全角スペースを◽︎で表示してくれる
    * [project-manager](https://atom.io/packages/project-manager)
      * 開いているプロジェクトを保存して次回起動時に呼び出したりできる
    * [Japanese Wrap](https://atom.io/packages/japanese-wrap)
      * ウィンドウのサイズによって日本語の折り返しなどをよしなにしてくれる
3. リアルタイムプレビュー機能を強化する
 * atomではデフォルトでHTMLのリアルタイムプレビュー機能が利用できる(control + Shift + m)が、デフォルトだとHTML上で読み込んでいるCSSは読み込んでくれない
  * 以下のプラグインをインストールで解決
  * [atom-html-preview](https://atom.io/packages/atom-html-preview)

### Gitの準備
1. [GitHub](https://github.com/)でリポジトリを作る
2. .git/configで設定を変更してローカルのディレクトリと同期する

### Monacaのプロジェクトを作成
1. MonacaLocalKitで`Command + n`でMonacaプロジェクト作成
2. 作業ディレクトリをGitの準備で作成したディレクトリにディレクトリを作成しそこを設定し、
テンプレートは`Onsen UI Master-Detail`にする（Git管理下のrootディレクトリだと作成できなかった）

## 参考
  * [GitHub 製エディタ Atom入門](http://qiita.com/k2works/items/1d25888fb3a05058e48f)
