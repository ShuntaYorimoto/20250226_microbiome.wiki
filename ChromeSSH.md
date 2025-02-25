# Webブラウザ Google ChromeでSSH接続

Webブラウザ Google Chromeの機能拡張「Secure Shell」を使うと、WebブラウザでSSH接続ができるようになる。

* Secure Shell: https://chromewebstore.google.com/detail/secure-shell/iodihamcpbpeioajjeobimgagajmlibd

## 機能拡張のインストール

Google Chrome はインストールされている前提。OSは問わない。

Google Chrome上で、Chrome ウェブストア：Secure Shell　にアクセス（https://chromewebstore.google.com/detail/secure-shell/iodihamcpbpeioajjeobimgagajmlibd）

<img src="https://raw.githubusercontent.com/ShuntaYorimoto/20250226_microbiome/master/wiki/img/250224a-Secure_Shell_-_Chrome.png" width="800">


Chromeに追加　ボタンをプッシュ。そうすると以下のようなダイアログがポップアップ。

<img src="https://raw.githubusercontent.com/ShuntaYorimoto/20250226_microbiome/master/wiki/img/250224b-Secure_Shell_-_Chrome.png" width="400">

Add extension　をクリック。これでインストール完了。

## How to use SSH

<img src="https://raw.githubusercontent.com/ShuntaYorimoto/20250226_microbiome/master/wiki/img/250224d-Secure_Shell_-_Chrome.png" width="800">


  * Chromeブラウザ上部バー右にある、機能拡張のボタンを押すと、上図のような Extensions ダイアログがポップアップされる。
  * Secure Shell を選択する。
  * 以下のような Connection Dialog が表示される。

<img src="https://raw.githubusercontent.com/ShuntaYorimoto/20250226_microbiome/master/wiki/img/250224e-Secure_Shell_-_Chrome.png" width="800">

  * username: user00 （自分のアカウント名に読み替える）
  * hostname: 54.249.100.124
  * port: 22
  * SSH Arguments: -o "PubkeyAuthentication no"

を入力する。

<img src="https://raw.githubusercontent.com/ShuntaYorimoto/20250226_microbiome/master/wiki/img/250224i-Connection_Dialog.png" width="800">

[ENTER] Connect を押すと接続開始。

<img src="https://raw.githubusercontent.com/ShuntaYorimoto/20250226_microbiome/master/wiki/img/250224j-user00_54_249_100_124_22_-_Secure_Shell_0_68.png" width="600">

パスワードを入力


<img src="https://raw.githubusercontent.com/ShuntaYorimoto/20250226_microbiome/master/wiki/img/250224k-user00_tara-aws-fd0___.png" width="600">

接続に成功すると上記のような画面になる。