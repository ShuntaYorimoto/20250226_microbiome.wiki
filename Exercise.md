# 概要
本演習では、細菌叢解析用統合解析プラットフォームである[QIIME2](https://qiime2.org/) (Bolyen et al., 2019) を用いて、16S rRNA遺伝子のアンプリコンシーケンシングデータを解析する。　　

解析対象は、長野県で採集したササコナフキツノアブラムシ _Ceratovacuna japonica_ のサンプル（1齢普通幼虫、1齢兵隊幼虫、成虫）である。[Quick-16S NGS Library Prep Kit](https://zymoresearch.eu/products/quick-16s-ngs-library-prep-kit?srsltid=AfmBOoqEraPliL7Piqs7vkHVJeUxuxrDSRgz7QD6KQXvj0DY9QSTnOTc) (Zymo Research) を用いてライブラリを作成した。それらを、イルミナシーケンサーMiSeqでpaired end 251 bpずつシーケンシングした（unpublished data）。ポジティブコントロールとして、既知の組成から成るZymoBIOMICS Microbial Community DNA Standardを用いた。　　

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

# UNIX基本コマンド

## ディレクトリの中身を見る (ls)
1. カレントディレクトリの内容を表示する。
```
ls
```
2. 指定したディレクトリの内容を表示する。
```
ls data
```

# QIIME2を用いた細菌叢解析

## Importing data
```
cd script
mkdir ../analysis/250226_import
```

```
qiime tools import \
  --type 'SampleData[PairedEndSequencesWithQuality]' \
  --input-path Manifest.tsv \
  --output-path ../analysis/250226_import/paired-end-demux.qza \
  --input-format PairedEndFastqManifestPhred33V2
```
stdout:
```
Imported Manifest.tsv as PairedEndFastqManifestPhred33V2 to ../analysis/250226_import/paired-end-demux.qza
```

```
qiime demux summarize \
  --i-data ../analysis/250226_import/paired-end-demux.qza \
  --o-visualization ../analysis/250226_import/paired-end-demux.qzv
```
stdout:
```
Saved Visualization to: ../analysis/250226_import/paired-end-demux.qzv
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
mkdir ../analysis/250226_dada2
```

```
qiime dada2 denoise-paired \
  --i-demultiplexed-seqs ../analysis/250226_import/paired-end-demux.qza \
  --p-trim-left-f 16 \
  --p-trim-left-r 24 \
  --p-trunc-len-f 250 \
  --p-trunc-len-r 250 \
  --p-n-threads 2 \
  --o-representative-sequences ../analysis/250226_dada2/rep-seqs-dada2.qza \
  --o-table ../analysis/250226_dada2/table-dada2.qza \
  --o-denoising-stats ../analysis/250226_dada2/stats-dada2.qza
```
stdout:
```
Saved FeatureTable[Frequency] to: ../analysis/250226_dada2/table-dada2.qza
Saved FeatureData[Sequence] to: ../analysis/250226_dada2/rep-seqs-dada2.qza
Saved SampleData[DADA2Stats] to: ../analysis/250226_dada2/stats-dada2.qza
```

```
qiime metadata tabulate \
  --m-input-file ../analysis/250226_dada2/stats-dada2.qza \
  --o-visualization ../analysis/250226_dada2/stats-dada2.qzv
```
stdout:
```
Saved Visualization to: ../analysis/250226_dada2/stats-dada2.qzv
```

## FeatureTable and FeatureData summaries

```
qiime feature-table summarize \
  --i-table ../analysis/250226_dada2/table-dada2.qza \
  --o-visualization ../analysis/250226_dada2/table-dada2.qzv \
  --m-sample-metadata-file sample-metadata.tsv
```

stdout:
```
Saved Visualization to: ../analysis/250226_dada2/table-dada2.qzv
```

```
qiime feature-table tabulate-seqs \
  --i-data ../analysis/250226_dada2/rep-seqs-dada2.qza \
  --o-visualization ../analysis/250226_dada2/rep-seqs-dada2.qzv
```

stdout:
```
Saved Visualization to: ../analysis/250226_dada2/rep-seqs-dada2.qzv
```

## Taxonomic analysis

```
mkdir ../analysis/250226_taxonomy
```

```
qiime feature-classifier classify-sklearn \
  --i-classifier silva-138-99-nb-classifier.qza \
  --i-reads ../analysis/250226_dada2/rep-seqs-dada2.qza \
  --o-classification ../analysis/250226_taxonomy/taxonomy.qza
```
stdout:
```
Saved FeatureData[Taxonomy] to: ../analysis/250226_taxonomy/taxonomy.qza
```

```
qiime metadata tabulate \
  --m-input-file ../analysis/250226_taxonomy/taxonomy.qza \
  --o-visualization ../analysis/250226_taxonomy/taxonomy.qzv
```
stdout:
```
Saved Visualization to: ../analysis/250226_taxonomy/taxonomy.qzv
```