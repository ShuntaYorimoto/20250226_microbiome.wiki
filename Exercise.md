# 本演習の概要

## Data

## UNIX基本コマンド

### ディレクトリの中身を見る (ls)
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

`Imported Manifest.tsv as PairedEndFastqManifestPhred33V2 to ../analysis/250226_import/paired-end-demux.qza`

```
qiime demux summarize \
  --i-data ../analysis/250226_import/paired-end-demux.qza \
  --o-visualization ../analysis/250226_import/paired-end-demux.qzv
```

`Saved Visualization to: ../analysis/250226_import/paired-end-demux.qzv`

## Sequence quality control and feature table construction with DADA2 option
## FeatureTable and FeatureData summaries
## Generate a tree for phylogenetic diversity analyses
## Alpha and beta diversity analysis
## Taxonomic analysis

