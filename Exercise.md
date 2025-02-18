# 本演習の概要

## Data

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

## [Advanced] Generate a tree for phylogenetic diversity analyses
## [Advanced] Alpha and beta diversity analysis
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