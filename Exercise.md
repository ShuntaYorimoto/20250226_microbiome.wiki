# 概要
本演習では、細菌叢解析用統合解析プラットフォームである[QIIME2](https://qiime2.org/) (Bolyen et al., 2019) を用いて、16S rRNA遺伝子のアンプリコンシーケンシングデータを解析する。　　

解析対象は、長野県で採集したササコナフキツノアブラムシ _Ceratovacuna japonica_ のサンプル（1齢普通幼虫、1齢兵隊幼虫、成虫）である。[Quick-16S NGS Library Prep Kit](https://zymoresearch.eu/products/quick-16s-ngs-library-prep-kit?srsltid=AfmBOoqEraPliL7Piqs7vkHVJeUxuxrDSRgz7QD6KQXvj0DY9QSTnOTc) (Zymo Research) を用いてライブラリを作成し、それらをIllumina MiSeqでシーケンシングした（paired end, 251 bp, unpublished data）。増幅箇所は16S rRNA遺伝子のV3-V4領域である。ポジティブコントロールとして、既知の組成から成るZymoBIOMICS Microbial Community DNA Standardを用いた。　　

本解析を通じて、各サンプルにおける細菌叢の組成を明らかにする方法を学ぶ。

## Data　
リードファイル (fastq.gz) は、`~/data/reads/`にある。`_R1`はRead1、`_R2`はRead2を意味する。

* Reproductive1stInstarNymph: ササコナフキツノアブラムシ1齢普通幼虫（生殖カースト）1匹の全身サンプル
* Soldier1stInstarNymph: ササコナフキツノアブラムシ1齢兵隊幼虫1匹の全身サンプル
* ReproductiveAdult: ササコナフキツノアブラムシ成虫（生殖カースト）1匹の全身サンプル
* ZymoBIOMICS-standard: [ZymoBIOMICS Microbial Community DNA Standard](https://zymoresearch.eu/collections/zymobiomics-microbial-community-standards/products/zymobiomics-microbial-community-dna-standard) 純粋培養された8種の細菌と2種の真菌から抽出したDNAを既知の比率で混合調製した参照サンプル

系統解析に用いるデータベースファイルやその他ファイルは、`~/data/`にある。

* silva-138-99-nb-classifier.qza: [SILVA rRNA database](https://www.arb-silva.de/) のfull-length 16S rRNA配列を基に、事前に訓練されたNaive Bayes分類器
* Manifest.tsv: リードファイルがある絶対パスが記載されたタブ区切りテキスト
* sample-metadata.tsv: サンプルのメタデータが記載されたタブ区切りテキスト

# UNIX入門
UNIXは、AT&T社のベル研究所で開発されたマルチユーザー・マルチタスクのオペレーションシステム（OS）である。現在では、LinuxやmacOSなど様々なUNIX互換OSが普及している。私たちは普段コンピュータをマウスでクリックして視覚的・直感的に操作するが（GUI, Graphical User Interface）、UNIXではキーボードからコマンド（文字列）を入力して操作する（CUI, Character User Interface）。バイオインフォマティクス解析でUNIXが使われる理由として、以下が挙げられる：

1. 次世代シーケンサーから得られる大規模なデータを効率的に処理できる
2. バイオインフォマティクス解析ツールの多くがUNIX環境で動作するように開発されている
3. 実行したコマンドを記録・共有しやすいため、解析手順の自動化や再現性・透明性の担保が可能になる

UNIXコマンドの習得には時間がかかるが、ここでは本演習に必要なものに絞って紹介する。

## UNIXのファイルシステム
UNIXのファイルシステムは、木のような階層構造として整理されている。UNIXにおけるファイルとディレクトリとは、WindowsやMacOSにおけるファイルとフォルダの概念とほぼ同義である。以下に、重要な概念を挙げる：

* ルートディレクトリ root directory (/): ファイルシステム全体の起点となる場所
* ホームディレクトリ home directory (~): ユーザーごとに割り当てられる作業スペースで、ログイン直後最初に位置する場所
* カレントディレクトリ current directory (.): 現在作業している場所
* 親ディレクトリ parent directory (..): カレントディレクトリの一つ上の階層のディレクトリ

UNIXの各種操作では、目的のファイルやディレクトリの位置を指定する必要がある。ファイルやディレクトリの場所を示す道筋をパス (path) と呼ぶ。ディレクトリの間はスラッシュ"/"で区切る。パスの表現方法には2種類ある：

* 絶対パス absolute path: ルートディレクトリから目的のファイルやディレクトリへの完全な道筋の記述  
ex) `/usr/shunta/exercise/data/genome.fasta`
* 相対パス relative path: カレントディレクトリから目的のファイルやディレクトリへの相対的な位置関係の記述  
カレントディレクトリが`/usr/shunta/exercise/`だと仮定すると、  
ex) `data/genome.fasta`  
ex2) `../script/run_qiime2.sh`  

「習うより慣れよ」ということで、実際に自分で手を動かして理解していこう。本演習では、身につけるためにもコピペではなく直打ちを推奨する。

## ディレクトリ内容を表示する (ls)
**書式: `ls [option] [path]`** (list)
* `ls`: カレントディレクトリの内容を表示する
* `ls data`: dataディレクトリの内容を表示する
* `ls ../`:　親ディレクトリの内容を表示する

ターミナルを開くと`username@hostname current_directory %`のように表示される（環境によって"%"の部分は"$"であることもある）。これはコマンド入力待ちの状態を表す。コマンドはReturnキーで実行する。コマンドの入力は半角英数字および記号のみを使うことに注意。  

ホームディレクトリ上で`ls data`と入力し、Returnキーを押してみよう。そうすると、以下のように表示される。
```
% ls data/
Manifest.tsv                   reads                          sample-metadata.tsv            silva-138-99-nb-classifier.qza
```

オプションを追加することで、コマンドの基本的な機能の変更・拡張をすることができる。ハイフン"-"に続けて既定の文字列を指定する。より細かい情報（ロング形式）を表示するため、`ls -l data`（数字の1ではなくアルファベットのエル）を実行してみよう。
```
% ls -l data/
total 426280
-rw-r--r--@  1 shntyrmt  staff       1254  2 18 18:35 Manifest.tsv
drwxr-xr-x@ 10 shntyrmt  staff        320  2 18 17:48 reads
-rw-r--r--@  1 shntyrmt  staff        585  2 18 18:53 sample-metadata.tsv
-rw-r--r--@  1 shntyrmt  staff  218245868  2 18 15:28 silva-138-99-nb-classifier.qza
```
各項目の意味は左から（詳細の説明は割愛）：
* ファイルの種類と権限
* ハードリンク数
* 所有者名
* グループ名
* ファイルサイズ（byte）
* 最終更新日時
* ファイル/ディレクトリ名  

複数のオプションを組み合わせることも可能である。`-h`オプションは、ファイルサイズを単位付きの短い数字で表示する。`ls -l -h data`または`ls -lh data`と実行してみよう。
```
% ls -lh data
total 426280
-rw-r--r--@  1 shntyrmt  staff   1.2K  2 18 18:35 Manifest.tsv
drwxr-xr-x@ 10 shntyrmt  staff   320B  2 18 17:48 reads
-rw-r--r--@  1 shntyrmt  staff   585B  2 18 18:53 sample-metadata.tsv
-rw-r--r--@  1 shntyrmt  staff   208M  2 18 15:28 silva-138-99-nb-classifier.qza
```

よく使うコマンドの機能やオプションは覚えておくと良いが、全ては覚えていられない。そんな時に役立つのが`man`コマンドだ。

## オンラインマニュアルを表示する (man)
**書式: `man [option] command_name`** (manual)
* `man ls`: `ls`コマンドのマニュアルを表示する

```
% man ls
NAME
     ls – list directory contents

SYNOPSIS
     ls [-@ABCFGHILOPRSTUWabcdefghiklmnopqrstuvwxy1%,] [--color=when] [-D format] [file ...]

DESCRIPTION
     For each operand that names a file of a type other than directory, ls displays its name as well as any requested, associated information. For each operand that names a file of type directory, ls displays the names of files contained within that directory, as well as any requested, associated information.

     If no operands are given, the contents of the current directory are displayed. If more than one operand is given, non-directory operands are displayed first; directory and non-directory operands are sorted separately and in lexicographical order.

     The following options are available:

     -@      Display extended attribute keys and sizes in long (-l) output.

     -A      Include directory entries whose names begin with a dot (‘.’) except for . and ...  Automatically set for the super-user unless -I is specified.
:
```
`man`を終了するにはqキー (quit) を押す。

## ディレクトリを作成する (mkdir)
**書式: `mkdir [option] directory_name`** (make directory)
* `mkdir tmp`: tmpディレクトリを作成する  

ホームディレクトリ上でtmpディレクトリを新規に作成しよう。
```
% mkdir tmp
```

`ls`コマンドでtmpディレクトリが作成されているか確認しよう。
```
% ls
data   tmp
```

ディレクトリを削除するときは`rmdir`コマンドを使う (remove directory)。
```
% rmdir tmp
```

## 作業ディレクトリの移動と表示 (cd, pwd)
**書式: `pwd`** （Print Working Directory）
**書式: `cd [path]`**（Change Directory）
* `pwd`: カレントディレクトリを表示
* `cd`: ホームディレクトリに移動
* `cd data`: dataディレクトリに移動
* `cd ../`: 親ディレクトリに移動

カレントディレクトリがホームディレクトリ上であることを確認しよう。その後、dataディレクトリに移動し、カレントディレクトリが変更されているか確認しよう。
```
% pwd
/usr/shntyrmt
% cd data
% pwd
/usr/shntyrmt/data
```

## ファイルの中身をページ単位で表示する (less)
**書式: `less [option] fine_name`** (opposite of more)
* `less genome.fasta`: genome.fastaファイルをページ単位で表示
* `less -S genome.fasta`: 画面幅より長い行を折り返さずに表示する（オプションのSは大文字）

dataディレクトリにあるsample-metadata.tsvファイルの中身を見てみよう。`-S`オプションをつけた時との違いを確認しよう（ターミナルの画面の大きさによって表示が異なる）。`less`を終了するにはqキー (quit) を押す。
```
% pwd
/usr/shntyrmt/data
% less sample-metadata.tsv
#SampleID       host_species    host_sex        host_age        host_caste      host_body_site  sample_size     collected_by    collection_year
#q2:types       categorical     categorial      categorical     categorical     categorial      numeric categorial      numeric
Reproductive1stInstarNymph      Ceratovacuna japonica   female  1st-instar      reproductive    whole body      1       Shunta Yorimoto 2018
ReproductiveAdult       Ceratovacuna japonica   female  adult   reproductive    whole body      1       Shunta Yorimoto 2018
Soldier1stInstarNymph   Ceratovacuna japonica   female  1st-instar      soldier whole body      1       Shunta Yorimoto 2018
ZymoBIOMICS-standard    NA      NA      NA      NA      NA      NA      Shunta Yorimoto 2018
sample-metadata.tsv (END)
% less -S sample-metadata.tsv
#SampleID       host_species    host_sex        host_age        host_caste      host_body_site  sample_size     collected_by    collection_year
#q2:types       categorical     categorial      categorical     categorical     categorial      numeric categorial      numeric
Reproductive1stInstarNymph      Ceratovacuna japonica   female  1st-instar      reproductive    whole body      1       Shunta Yorimoto 2018
ReproductiveAdult       Ceratovacuna japonica   female  adult   reproductive    whole body      1       Shunta Yorimoto 2018
Soldier1stInstarNymph   Ceratovacuna japonica   female  1st-instar      soldier whole body      1       Shunta Yorimoto 2018
ZymoBIOMICS-standard    NA      NA      NA      NA      NA      NA      Shunta Yorimoto 2018
sample-metadata.tsv (END)
```

UNIXには入力補完機能（tabキー）が存在する。キーボード入力の省略や複雑なファイル名の入力ミス防止にもなる。コマンド名にも使える。
```
% less reads/Re
# ここまで入力してtabキーを押すと、
% less reads/Reproductive
# 一意に決まらない場合は、上記のように一意になるところまでを展開する。ここで再度tabキーを押すと、候補の一覧を表示できる。
% less reads/Reproductive
Reproductive1stInstarNymph_R1.fastq.gz  Reproductive1stInstarNymph_R2.fastq.gz  ReproductiveAdult_R1.fastq.gz           ReproductiveAdult_R2.fastq.gz
```

次に、本演習で扱う生リードファイルの中身を見てみよう。readsディレクトリにあるReproductive1stInstarNymph_R1.fastq.gzを`less`コマンドで開こうとすると、「これ、バイナリファイルだと思うんだけど、本当に見るの？」と聞かれる。yキー（yes）を押すと、ヒトには理解できない文字列が表示される。
```
% less -S reads/Reproductive1stInstarNymph_R1.fastq.gz 
"reads/Reproductive1stInstarNymph_R1.fastq.gz" may be a binary file.  See it anyway?
^_<8B>^H^D^@^@^@^@^@<FF>^F^@BC^B^@H <ED><9D><C9>~<E3>8<92><87><EF><F5>^T}<EF><9F>-nZhg<9A>ESCH<EA>2s<F2>e<DE><FF>E^F<FF><88><C0>JJ^D<DD>άj)<A3>J^R^PX(+<BE>^L<AC>^D<DB><FF><C9><F2><AC><<BF>]<B2><B7><CC><C8><CB>\T<C7><FF>{<CB><DF><F2><<D3>o<C7><D3>Y<BF>_N<E7>^?<E5>o<FF><FB><96><BD>͟<DD><DC><CD>s<F7><EF><CF><CF><EE>s^^<E6><EE><AF>a<F8><EC><86>y<9E>?<E7>y<E8><F0><BF>^N<E8>^L<9D>N<D7>^Y<BA>A<87>t\<E7><EC>t<EA><F0>9<A3><98>^NQ<F1>A<EB>?g^Du<A2><FE>^_^Y><91><FD>^SZ<AD><D0>Uk<85><CE><F4><89>T<CA>DZ<FA>^Z<BA><8E>^N<FF>#^K2<EA><AA>:<CA>: ;U<88>kv<FA>2<B8><9E>V^O<B8><DC><C0>_<93>.<8E><AB><D0><D7><EF><E8>/й<F0><8D><A8>R^T<E6>j<F1><ED><<B9>BT<86>K<D3><F7><FB><FC><FC><EB><DF>^?}t]<FE><91><E7>y<A7>Ԕg]6ͽ<CE>?<CD><F3><95>E^B<F3><rh<B6>*^]<C4>^Oe2<B0><8E><82>tA^W<A7><B4>iBh2u<D8><FC><93>^Mq<92><AE>^N<81><F1>:s
<BD><EC>epI<FE><D0>om<CB>       s<D3>w}<DB>L,<AD>|<8E><F2><D9>O<E3>ض<A4><85><CA>$k<F9><AB><DD><C6><E7>\d<95><C6><E7>\o<E2><83>?<9A><C8>x*|<B4><BA><E9>4><F9><C7>G;6^_C<AE><F1>A<C5>bScg<FA>y&<87><8E><A4><91><D8>L^N^A֊<82><E3>$^S<BF><E9><FF>(<E4>%<AC><89>!<A0>^Q󇢕^F<99><A9>_<E2>cK<EB>^P<CA>K<D4>^F<D2><F0><A9><CA><E2><AC><F1><A9>O<9B><F8><C0><F8>^O<EF>}<90>7<F4>>^_]<8E><FF><B4><FB><E9><F2>l<D4>V<85><F7>q<94>^X^L|<9D>^U<D2<D2><DE>P<FB>qy<F9>^R<C7>EPP<80>%we<94><D6><C7>9Z<F9><E2>V^V<F8>xb<F0><E9>^Cm^R><F5>E{<9F>:+<93><F0>yN<EF><F3>QveѩB<FF><A4><F8>!<C8>1X۱<90><85>"<D5>^W<F0><E1>w^GFD^Q5<87>AV<A3>\ǧ5>L#o<D0>^H^Qa<E9>{<AB><F5><92>S<F0><B9>h<F7><A3><F1>)<8F>^?<F0><B9><81>O<DF>w]<AB>4><A8><U+008A>1<9E>Ț<EE>^K<F8>l
```

".gz"拡張子は、`gzip`で圧縮されたアーカイブファイルであることを意味する。NGSデータは巨大であるため、圧縮して保存されることが多い。いちいち展開するのは面倒だしディスク容量を圧迫してしまう。そんな時に役立つのが`zless`コマンドだ。

## 圧縮ファイルの中身をページ単位で表示する (zless)
**書式: `zless [option] fine_name`**  
* `zless genome.fasta.gz`: genome.fasta.gzファイルをページ単位で表示
* `zless -S genome.fasta.gz`: 画面幅より長い行を折り返さずに表示する（オプションのSは大文字）

```
% zless reads/Reproductive1stInstarNymph_R1.fastq.gz
@M01037:80:000000000-G245Y:1:1101:15671:1867 1:N:0:GTAGAGGA+TTATGCGA
CCTACGGGTGGCAGCAGTGGGGAATATTGCACAATGGGCGAAAGCCTGATGCAGCTATGCCGCGTGTATGAAGAAGGCCTTTGGGTTGTAAAGTACTTTCGTTAAGGAAGAAAAGTAGTAGACTAATAATCTTTTACTGTGACGTTACTTAAAGAAGAAGCACCGGCTAACTCCGTGCCAGCAGCCGCGGTAATACGGAGGGTGCTAGCGTTAATCAGAATTACTGGGCGTAAAGAGCACGTAGGTTGTTT
+
>AA1>111ADDF10A0FGBGGGFGGHHHHHHHGGHHHHHGGEGGHHHHGHHGGHHHHHHGHGGGGGGHHHHHGHHHHHHHHHHGGGGCGHHHHHHHHHHHGHHHFFHHHHFGHHHHGHHHGHHHHHHHFHGHHHHHHHGHHHHGGGHGHHHEHGFHGHHHGHHHGGGGGGHHHHGHGGHHHGHGHHG@@GGGGGGG?BAB@?FFFFFFF@FFFFFFFEFFFFFFFBFEE@@@FFFFEFFF@FFFFFFFFFF
:
```

今閲覧しているFASTQファイルは、NGSから得られる配列データを格納する標準的なファイル形式である。塩基配列情報と1塩基ごとの品質情報（Quality value）を1つのファイルで管理できる。上記のように、1つの配列（リード）につき4行で構成されている：

1. 配列ID（@で始まる）: 機器名、レーン番号、座標などの情報を含む
2. 塩基配列
3. プラス記号（+）: "+"の後に配列IDを記載することもある（省略可能）
4. クオリティスコア：各塩基の信頼性を示す。ASCII文字でエンコードされている。

このFASTQのように、次世代シーケンサー解析ではさまざまなデータフォーマットが存在する。データフォマットとは、データを記録・保存する際の規則的な形式のことである。これらの標準フォーマットを使用することで、異なる研究機関・研究者間でのデータ共有やNGS解析ツールの開発を効率よく正確に行える。そのため、各フォーマットの基本的な構造と意味を理解することは、バイオインフォマティクス解析において必須のスキルとなっている。

## コンピュータ間でファイルを安全に転送する (scp)
**書式: `scp [option] source target`** （Secure Copy）
* `scp genome.fasta username@remote_host:/home/shntyrmt/data/`: ローカルマシンのカレントディレクトリにあるgenome.fastaファイルをリモートマシンのdataディレクトリにコピーする
* `scp username@remote_host:/home/shntyrmt/analysis/results.txt .`: リモートマシンのanalysisディレクトリにあるresults.txtファイルをローカルマシンのカレントディレクトリにコピーする  

scpを実行するとパスワード入力を求められるので、パスワードを入力する（入力時にパスワードは画面に表示されない）。本演習で頻繁に使う。

## 今後のUNIX学習の指針
ここでは、本演習に必要最低限なUNIXコマンドや概念を紹介した。この他にも基本コマンドとして、
`cat`, `head`, `tail`, `cp`, `mv`, `rm`, `wc`, `cut`, `ln`, `sort`, `uniq`, `chmod`, `grep`, `sed`, `awk`, `gzip`, `tar`, `top`
等、枚挙に遑がない。また、その他重要な概念として、
ワイルドカード、ファイル・ディレクトリのアクセス権、リダイレクション、パイプ、シェルスクリプト、コマンドサーチパス、正規表現等が挙げられる。これらの習得には時間を要すが、一度マスターすればデータの扱いが格段に楽になる。本ページの末尾に掲載したReferencesなどを参考に、継続的な学習を推奨する。

# QIIME2を用いた細菌叢解析
QIIME2 (Quantitative Insights Into Microbial Ecology 2, チャイムツーと読む) は、生データ処理から ASV (Amplicon Sequence Variant) の決定、多様性解析、系統解析、データの可視化など様々な機能を提供する、マイクロバイオーム（microbiome, 微生物叢）の解析に特化したオープンソースのバイオインフォマティクスプラットフォームである。特徴として、全ての解析過程が記録され再現可能なデータ追跡システムを備えている。また、様々な解析ツールをQIIME2プラグインとして追加し機能拡張することができる。QIIME2論文（Bolyen et al., 2019, _Nature Biotechnology_）の被引用数は2025年2月20日時点で17,377となっており、マイクロバイオーム研究における標準的な解析ツールとして広く利用されている。

## Core concepts of data files: QIIME2 artifacts and visualizations
QIIME2特有のデータファイル形式として、 artifacts（拡張子`.qza`）とvisualizations（拡張子`.qzv`）が存在する。
* artifacts: QIIME2で生成されるデータ。データ本体とメタデータ（データの種類、形式、生成過程などの情報）が含まれる。言わばQIIME2システム内での「共通言語」のようなもので、FASTQデータ等からartifactsに変換し、以後の解析を進める。
* visualizations: 解析結果の表示形式。統計量の表、インタラクティブな可視化、静的画像など様々な形式でartifactsに含まれるデータを視覚的に表現する。最終出力であるため、次の解析の入力としては使用できない。visualizationsの中身は、専用のウェブサイトQIIME2 View (https://view.qiime2.org/) で閲覧できる。QIIME2 Viewはクライアントサイドのアプリケーションとして動作する、つまりユーザーのローカルマシン（ブラウザ）上で`.qza`や`.qzv`ファイルが処理されるため、データがインターネット上のサーバーに送信されることがなく、未公開データの機密性を保持できる。また、QIIME2をインストールしていない共同研究者とも容易に共有することができる。

## Importing data
さて、前説はこれくらいにして本題に入ろう。まず、リードファイルをartifacts形式に変換する。この作業は、入力ファイルのデータ形式や内容、ファイル名の付け方によって使用するオプションが異なる。 
 
現在のNGSでは、複数のサンプルに固有のバーコード（インデックス配列）を付与し、1回のシーケンス実行（ラン）で同時に処理することが一般的である。このように混合された状態をmultiplexedデータと呼び、バーコード情報を用いて各サンプルのデータを仕分けた状態をdemultiplexedデータと呼ぶ。近年は、公共データベースやシーケンス業者からの納品時点で、demultiplexed形式のデータとなっていることが標準的である。  

本演習で用いるデータは、demultiplexed形式である。この形式のデータを入力する場合、"Manifest file"の使用が推奨される。"Manifest file"は、タブ区切り形式（.tsv）のテキストファイルで、サンプルIDと対応するFASTQファイルの絶対パスを関連付ける。では、すでに用意されている`~/data/Manifest.tsv`の内容を確認してみよう。ホームディレクトリ上で`less`コマンドを使用して内容を表示する。

```
less -S data/Manifest.tsv
sample-id	forward-absolute-filepath	reverse-absolute-filepath
Reproductive1stInstarNymph	/Users/shntyrmt/data/reads/Reproductive1stInstarNymph_R1.fastq.gz	/Users/shntyrmt/data/reads/Reproductive1stInstarNymph_R2.fastq.gz
ReproductiveAdult	/Users/shntyrmt/data/reads/ReproductiveAdult_R1.fastq.gz	/Users/shntyrmt/data/reads/ReproductiveAdult_R2.fastq.gz
Soldier1stInstarNymph	/Users/shntyrmt/data/reads/Soldier1stInstarNymph_R1.fastq.gz	/Users/shntyrmt/data/reads/Soldier1stInstarNymph_R2.fastq.gz
ZymoBIOMICS-standard	/Users/shntyrmt/data/reads/ZymoBIOMICS-standard_R1.fastq.gz	/Users/shntyrmt/data/reads/ZymoBIOMICS-standard_R2.fastq.gz
```

では、リードファイルをartifacts形式に変換しよう。

```
qiime tools import \
  --type 'SampleData[PairedEndSequencesWithQuality]' \
  --input-path data/Manifest.tsv \
  --output-path analysis/paired-end-demux.qza \
  --input-format PairedEndFastqManifestPhred33V2
```

* `--type TEXT`: 作成されるartifactsの形式を指定する。今回はpaired-endのFASTQファイルのため、`'SampleData[PairedEndSequencesWithQuality]'`と入力する。
* `--input-path PATH`: 入力すべきファイルまたはディレクトリのパスを指定する。今回は各サンプルの絶対パスが書かれている`data/Manifest.tsv`と入力する。
* `--output-path PATH`: artifactsの出力先を指定する。今回はanalysisディレクトリに、`paired-end-demux.qza`という名前で保存する。
* `--input-format TEXT`: 入力ファイルの形式を指定する。今回はpaired-endのdemultiplexedしたFASTQファイルのため、`PairedEndFastqManifestPhred33V2`と入力する。  

上記のコマンドが問題なく実行された場合は、標準出力（standard output, stdout）に以下の文言が出力される。  
stdout:
```
Imported Manifest.tsv as PairedEndFastqManifestPhred33V2 to analysis/paired-end-demux.qza
```

多くのソフトウェアは、`-h`や`--help`オプションを追加するとそのコマンドの使い方を教えてくれる。本演習では必要最低限のオプションのみ解説するが、原文の確認や他のオプションを調べたい場合は、以下のように実行すると良い。

```
qiime tools import --help
```

出力されたartifactsからvisualizationsを作成しよう。

```
qiime demux summarize \
  --i-data analysis/paired-end-demux.qza \
  --o-visualization analysis/paired-end-demux.qzv
```

* `--i-data ARTIFACT`: demultiplexedした配列情報を含むartifactsのパスを指定する。
* `--o-visualization VISUALIZATION`: 可視化した結果の出力先を指定する。  

stdout:
```
Saved Visualization to: analysis/paired-end-demux.qzv
```

サーバ上にある`paired-end-demux.qzv`をローカルにダウンロードする場合は、ローカル環境で`scp`コマンドを用いる。

```
scp username@remote_host:/home/username/analysis/paired-end-demux.qzv ./
```

[QIIME2 View](https://view.qiime2.org/)に`paired-end-demux.qzv`をdrag&dropし、入力ファイルの統計量を眺めてみよう。

## Sequence quality control and feature table construction with DADA2 option
このステップでは、以下の処理を一度に行い信頼性の高い配列データを抽出する。

* quality filtering: Quality scoreに基づき、信頼性の低い配列部分を除去する。
* primer trimming: PCR増幅の際に用いたプライマー配列部分を除去する。
* denoise errors: データからerror rates（ex. A2C, A2G, ...）を学習し、統計的に真のsequence variantsを抽出する。
* merge paired reads: forward readsとreverse-complemented reverse readsをmergeし、contig配列を作成する。mergeするには少なくとも12塩基のoverlapが必要（default条件）。ペアが見つからない配列、overlap領域が不十分な配列、結合部分のミスマッチが多い配列は除去される。
* remove chimeric contigs: キメラ配列（異なる生物由来の配列が人工的に結合したもの）を除去する。存在量の多い配列を親配列とみなし、検査対象の配列が2つの異なる親配列から再構成可能かを確認する。　　

`paired-end-demux.qzv`の"Interactive Quality Plot"を確認すると、forward, reverseともに251塩基目のQuality scoreが若干低いことがわかる。また、本演習で用いるデータのライブラリ作成で用いたキットのプロトコルには、V3-V4領域を増幅する際のプライマー配列長はforwardが16 bp、reverseが24 bpとある。これらの情報をもとに、QIIME2でdada2を動かしてみよう。

```
qiime dada2 denoise-paired \
  --i-demultiplexed-seqs analysis/paired-end-demux.qza \
  --p-trim-left-f 16 \
  --p-trim-left-r 24 \
  --p-trunc-len-f 250 \
  --p-trunc-len-r 250 \
  --p-n-threads 2 \
  --o-representative-sequences analysis/rep-seqs-dada2.qza \
  --o-table analysis/table-dada2.qza \
  --o-denoising-stats analysis/stats-dada2.qza
```

* `--i-demultiplexed-seqs ARTIFACT`: demultiplexedした配列情報を含むartifactsのパスを指定する。
* `--p-trim-left-f INTEGER`: forward read配列の5'末端から、この数値で指定した位置までの塩基を除去する（primer trimming）。
* `--p-trim-left-r INTEGER`: reverse read配列の5'末端から、この数値で指定した位置までの塩基を除去する (primer trimming)。
* `--p-trunc-len-f INTEGER`: forward read配列の3'末端を、この数値で切断する（quality filtering）。
* `--p-trunc-len-r INTEGER`: reverse read配列の3'末端を、この数値で切断する（quality filtering）。
* `--p-n-threads NTHREADS`: 並列処理に使用するスレッド数。この数値を大きくすると、計算が早く終わりやすい。
* `--o-representative-sequences ARTIFACT`: ASV配列を出力する。
* `--o-table ARTIFACT`: 各サンプルにおけるASVの出現頻度を出力する。
* `--o-denoising-stats ARTIFACT`: filtering, denoising, merging, chimera removalの各ステップにおける統計情報を出力する。  



stdout:
```
Saved FeatureTable[Frequency] to: analysis/table-dada2.qza
Saved FeatureData[Sequence] to: analysis/rep-seqs-dada2.qza
Saved SampleData[DADA2Stats] to: analysis/stats-dada2.qza
```

```
qiime metadata tabulate \
  --m-input-file analysis/stats-dada2.qza \
  --o-visualization analysis/stats-dada2.qzv
```
stdout:
```
Saved Visualization to: analysis/stats-dada2.qzv
```

## FeatureTable and FeatureData summaries

```
qiime feature-table summarize \
  --i-table analysis/table-dada2.qza \
  --o-visualization analysis/table-dada2.qzv \
  --m-sample-metadata-file data/sample-metadata.tsv
```

stdout:
```
Saved Visualization to: analysis/table-dada2.qzv
```

```
qiime feature-table tabulate-seqs \
  --i-data analysis/rep-seqs-dada2.qza \
  --o-visualization analysis/rep-seqs-dada2.qzv
```

stdout:
```
Saved Visualization to: analysis/rep-seqs-dada2.qzv
```

## Taxonomic analysis

```
qiime feature-classifier classify-sklearn \
  --i-classifier data/silva-138-99-nb-classifier.qza \
  --i-reads analysis/rep-seqs-dada2.qza \
  --o-classification analysis/taxonomy.qza
```
stdout:
```
Saved FeatureData[Taxonomy] to: analysis/taxonomy.qza
```

```
qiime metadata tabulate \
  --m-input-file analysis/taxonomy.qza \
  --o-visualization analysis/taxonomy.qzv
```
stdout:
```
Saved Visualization to: analysis/taxonomy.qzv
```

```
qiime taxa barplot \
  --i-table analysis/table-dada2.qza \
  --i-taxonomy analysis/taxonomy.qza \
  --m-metadata-file data/sample-metadata.tsv \
  --o-visualization analysis/taxa-bar-plots.qzv
```
stdout:
```
Saved Visualization to: analysis/taxa-bar-plots.qzv
```

# References
## Web links
* QIIME2: https://qiime2.org/
* NIBB GITC NGS解析入門: https://github.com/nibb-unix
## Textbook
* 『新Linux/UNIX入門 第3版』SB Creative、林晴比古、ISBN: 978-4-7973-6984-7