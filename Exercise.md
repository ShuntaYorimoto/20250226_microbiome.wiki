# 概要
本演習では、細菌叢解析用統合解析プラットフォームである[QIIME2](https://qiime2.org/) (Bolyen et al., 2019) を用いて、16S rRNA遺伝子のアンプリコンシーケンシングデータを解析する。　　

解析対象は、長野県で採集したササコナフキツノアブラムシ _Ceratovacuna japonica_ のサンプル（1齢普通幼虫、1齢兵隊幼虫、成虫）である。[Quick-16S NGS Library Prep Kit](https://zymoresearch.eu/products/quick-16s-ngs-library-prep-kit?srsltid=AfmBOoqEraPliL7Piqs7vkHVJeUxuxrDSRgz7QD6KQXvj0DY9QSTnOTc) (Zymo Research) を用いてライブラリを作成し、それらをIllumina MiSeqでシーケンシングした（paired end, 251 bp, unpublished data）。ポジティブコントロールとして、既知の組成から成るZymoBIOMICS Microbial Community DNA Standardを用いた。　　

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

「習うより慣れよ」。実際に自分でキーボードを叩いて理解していこう。その他、事前に伝えておくべきことは：
* コマンドは改行キーで実行する
* コマンドの入力は半角英数字および記号のみ使う

## ディレクトリ内容を表示する (ls)
### 書式: `ls [option] [path]`
* `ls`: 
* `ls data`: 
* `ls ../`:

```
mkdir analysis
```

# QIIME2を用いた細菌叢解析

## Importing data

```
qiime tools import \
  --type 'SampleData[PairedEndSequencesWithQuality]' \
  --input-path data/Manifest.tsv \
  --output-path analysis/paired-end-demux.qza \
  --input-format PairedEndFastqManifestPhred33V2
```
stdout:
```
Imported Manifest.tsv as PairedEndFastqManifestPhred33V2 to analysis/paired-end-demux.qza
```

```
qiime demux summarize \
  --i-data analysis/paired-end-demux.qza \
  --o-visualization analysis/paired-end-demux.qzv
```
stdout:
```
Saved Visualization to: analysis/paired-end-demux.qzv
```

サーバ上のファイルをローカルにダウンロードする場合は、ローカル環境で`scp`コマンドを用いる。
```
scp [username]@[IP address]:/path/to/file.txt /path/to/local_directory
```
今回の場合は、
```
scp [username]@[IP address]:/home/[username]/analysis/250226_import/paired-end-demux.qzv ./
```

[QIIME2 View](https://view.qiime2.org/)に`paired-end-demux.qzv`をdrag&dropし、入力ファイルの統計量を確認する。

## Sequence quality control and feature table construction with DADA2 option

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

# Reference
## Web links
* QIIME2: https://qiime2.org/
## Textbook
* 『新Linux/UNIX入門 第3版』SB Creative、林晴比古、ISBN: 978-4-7973-6984-7