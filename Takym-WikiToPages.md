[Takym](Takym) > **WikiToPages**

# GitHub Wiki を GitHub Pages に変換する仕組み

## 現在、提案中の仕組み
* 特になし

## 現行の仕組み #23
* [最新の `UpdateWikiSubmodule.yml` の内容](https://github.com/osdev-jp/osdev-jp.github.io/blob/master/.github/workflows/UpdateWikiSubmodule.yml)
* [プルリクエスト #23](https://github.com/osdev-jp/osdev-jp.github.io/pull/23) / [`UpdateWikiSubmodule.yml` の内容](https://github.com/osdev-jp/osdev-jp.github.io/pull/23/changes#diff-423a0dc42d7415089fc5930b5e9c83be1f3305f804524c495bcc5f6788946fd6)

1. 次の条件の何れかが満たされた時に GitHub Actions のワークフロー「[Update Wiki Submodule](https://github.com/osdev-jp/osdev-jp.github.io/actions/workflows/UpdateWikiSubmodule.yml)」が作動する：
    * [`master`](https://github.com/osdev-jp/osdev-jp.github.io/tree/master) ブランチが更新された時
    * `master` ブランチに対してプルリクエストが開かれた時（閉じられたプルリクエストが再び開かれた場合も含む）
    * 日本時間における毎日午前03時00分（UTC における18時00分）
        * 2026年11月24日09時00分現在、日本時間で[05時23分](https://github.com/osdev-jp/osdev-jp.github.io/actions/runs/39066471470/job/117495092253)から[10時46分](https://github.com/osdev-jp/osdev-jp.github.io/actions/runs/43998048862/job/133754896101)までの間で何故か実行時間にバラツキがある。
            * <small>（日時が確認できない場合は、右端の歯車アイコンを押下してメニューから「Show timestamps」を有効化してみてください。）</small>
    * 手動で呼び出された時
2. 最新の `master` ブランチに移動する。
3. サブモジュールを同期する。これによって、`wiki` ディレクトリの内容が読み込まれる。
4. `wiki` ディレクトリへ移動し、ウィキの最新の状態を取得する。
5. コミット者情報を [`github-actions[bot]`](https://github.com/actions/checkout/blob/main/README.md#push-a-commit-using-the-built-in-token) に設定する。
6. コミットを作成し、プッシュする。
7. GitHub Pages が Markdown を HTML へ変換してウェブサイトとして公開する。
    * GitHub Pages は Jekyll を利用している。

* 尚、上手く動作しなかった時の保険として Dependabot の設定は、残してある。

## 廃案 #23
* [プルリクエスト #23](https://github.com/osdev-jp/osdev-jp.github.io/pull/23) / [`MergeDependabotPR.yml` の内容](https://github.com/osdev-jp/osdev-jp.github.io/blob/74ee8c42dcbd2dda8e9849ea2976e9c2e045ab46/.github/workflows/MergeDependabotPR.yml)

1. GitHub Wiki を更新する。
2. 一日おきに Dependabot が更新を確認し、更新があればプルリクエストを作成する。
3. GitHub Actions のワークフロー「Merge Dependabot PR」が作動する。
4. プルリクエストが自動的にマージされる。
    * Dependabot が作成し、尚且つ `dependencies` と `submodules` の二つのラベルを持つプルリクエストのみをマージする様にしている。
5. GitHub Actions が Markdown を HTML へ変換してウェブサイトとして公開する。
    * GitHub Actions は Jekyll を利用している。

* サードパーティ製のワークフロー（[`KeisukeYamashita/auto-pull-request-merge@v1`](https://github.com/KeisukeYamashita/auto-pull-request-merge/releases/tag/v1)）を呼び出している。

## 以前の仕組み #6
* [プルリクエスト #6](https://github.com/osdev-jp/osdev-jp.github.io/pull/6) / [設定ファイルの内容](https://github.com/osdev-jp/osdev-jp.github.io/pull/6/changes)

1. GitHub Wiki を更新する。
2. 一ヶ月おきに Dependabot が更新を確認し、更新があればプルリクエストを作成する。
3. プルリクエストを手動でマージする。
4. GitHub Pages が Markdown を HTML へ変換してウェブサイトとして公開する。
    * GitHub Pages は Jekyll を利用している。

## メモ
* GitHub Wiki をサブモジュールとして `wiki` ディレクトリへ埋め込んでいる。
* Dependabot はサブモジュールの更新を検知する事ができる。
* リポジトリの権限を保有していれば、<https://github.com/osdev-jp/osdev-jp.github.io/network/updates> から強制的に Dependabot を実行できる。
* リポジトリの権限を保有していれば、手動で [Update Wiki Submodule](https://github.com/osdev-jp/osdev-jp.github.io/actions/workflows/UpdateWikiSubmodule.yml) を実行できる。
* ステータスバッジの表示例：
    * [![Update Wiki Submodule](https://github.com/osdev-jp/osdev-jp.github.io/actions/workflows/UpdateWikiSubmodule.yml/badge.svg)](https://github.com/osdev-jp/osdev-jp.github.io/actions/workflows/UpdateWikiSubmodule.yml)
    * [![Update Wiki Submodule](https://github.com/Takym/osdev-jp/actions/workflows/UpdateWikiSubmodule.yml/badge.svg)](https://github.com/Takym/osdev-jp/actions/workflows/UpdateWikiSubmodule.yml)（フォーク）
