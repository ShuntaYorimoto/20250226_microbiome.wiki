# 概要

本講習会では、クラウド環境（AWS）を使用してハンズオン演習を行う。  

UNIXのコマンドライン環境でソフトウェアを実行する。AWS上に以下のスペックの仮想サーバを立ち上げており、Ubuntuと呼ばれるLinux OSの一種がインストールされている。受講生は手持ちのコンピュータから、この仮想サーバにSSH (Secure Shell) でログインして、作業をする。ログイン先のサーバには演習用の環境が構築済みであり、必要なソフトウェアとデータが事前に設定してある。

## サーバ情報

* IP address: [メールで連絡済]
* OS: Ubuntu 24.04 LTS
* Instance type: m6a.4xlarge (16 cores; 64GB RAM; 第3世代 AMD EPYCプロセッサ) 

## アカウントとパスワード

受講生一人一人に、アカウントとパスワードを発行した。AWSのサーバのログインに両者が必要である。

サーバにSSHで接続しコマンドラインで作業するためには、「ターミナルエミュレータ」と呼ばれる類のソフトウェアが必要である。さまざまなターミナルが存在するがOS毎に代表的なものを紹介する。

# macOS

MacOSの場合、標準でターミナル(Terminal.app）がインストールされているので、一般的にはそれを使えば良い。

1. [Finder]を開く。
2. [アプリケーション] -> [ユーティリティ] ディレクトリを選択する。
3. [ターミナル.app]を起動する。
4. 表示されたターミナル画面で、以下のコマンドを入力する。

```
ssh username@remote_host
```
上記の`username`と`remote_host`は、事前にメールで伝えた内容に置き換える。

5. `password:`と表示されたら、メールで伝えたパスワードを入力する（入力時にパスワードは画面に表示されない）。

詳細は、基礎生物学研究所のトレーニングコースの資料を参照いただきたい。

* [Mac UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2025mar-rnaseq/blob/main/documents/terminal.pdf)


# Windows10/11

Windows Subsystem for Linux（WSL、Linux用Windowsサブシステム）を使う。

WSLの構築方法は、基礎生物学研究所のトレーニングコースの資料を参照いただきたい。

* [Windows10 UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2025mar-rnaseq/blob/main/documents/WSL_win10.pdf)
* [Windows11 UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2025mar-rnaseq/blob/main/documents/WSL_win11.pdf)

ログイン方法は Mac の項で書いたのと同じ。

ターミナル画面で、以下のコマンドを入力する。

```
ssh username@remote_host
```
上記の`username`と`remote_host`は、事前にメールで伝えた内容に置き換える。

`password:`と表示されたら、メールで伝えたパスワードを入力する（入力時にパスワードは画面に表示されない）。

# その他の方法

## Webブラウザ「Google Chrome」の機能拡張 Secure Shell を使う

* [[ChromeSSH]]

## VSCode を使う

（中級者以上向け）プログラマに人気の [Visual Studio Code (VSCode)](https://code.visualstudio.com/) に、Remote SSH の拡張機能をインストールする。詳細は、ネットや成書に情報が多数あるので、自分で調べてください。

# ユーザー環境

各ユーザーのホームディレクトリの直下に、data ディレクトリがあり、その中に今回の演習で使うデータが保存されている。

  * ~/data

## 解析環境のアクティベーション

演習用サーバには、Qiime2など今回の解析に必要なソフトウェアが、conda　というパッケージ管理システムでインストールしてある。ログイン後に明示的に解析環境をアクティベーションする必要がある。以下のコマンドを入力する。

```
conda activate fdenv25a
```

Qiime2のコマンドが使えるかどうか、確認してみよう。

```
 qiime --help
```

ヘルプドキュメントが表示されれば成功。