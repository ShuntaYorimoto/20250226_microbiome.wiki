# 概要
本演習では、細菌叢解析用統合解析プラットフォームである[QIIME2](https://qiime2.org/) (Bolyen et al., 2019) を用いて、16S rRNA遺伝子のアンプリコンシーケンシングデータを解析する。なお、UNIXコマンドに不慣れな場合は、本演習に必要なものに絞って解説した[[UNIX入門|UNIX_basic]]を事前に確認しておくことを推奨する。  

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
% less -S data/Manifest.tsv
sample-id	forward-absolute-filepath	reverse-absolute-filepath
Reproductive1stInstarNymph	/Users/shntyrmt/data/reads/Reproductive1stInstarNymph_R1.fastq.gz	/Users/shntyrmt/data/reads/Reproductive1stInstarNymph_R2.fastq.gz
ReproductiveAdult	/Users/shntyrmt/data/reads/ReproductiveAdult_R1.fastq.gz	/Users/shntyrmt/data/reads/ReproductiveAdult_R2.fastq.gz
Soldier1stInstarNymph	/Users/shntyrmt/data/reads/Soldier1stInstarNymph_R1.fastq.gz	/Users/shntyrmt/data/reads/Soldier1stInstarNymph_R2.fastq.gz
ZymoBIOMICS-standard	/Users/shntyrmt/data/reads/ZymoBIOMICS-standard_R1.fastq.gz	/Users/shntyrmt/data/reads/ZymoBIOMICS-standard_R2.fastq.gz
```

解析結果を保存するディレクトリを作成しよう。ホームディレクトリ上で`mkdir`コマンドを使用してanalysisディレクトリを作成する。
```
% mkdir analysis
```

では、リードファイルをartifacts形式に変換しよう。

```
% qiime tools import \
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
% qiime tools import --help
```

リードのクオリティを確認するため、`paired-end-demux.qza`を可視化しよう。

```
% qiime demux summarize \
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
% scp username@remote_host:/home/username/analysis/paired-end-demux.qzv ./
```

[QIIME2 View](https://view.qiime2.org/)に`paired-end-demux.qzv`をdrag&dropし、"Interactive Quality Plot"を眺めてみよう。

## Sequence quality control and feature table construction with DADA2 option
QIIME2にはデータの品質管理手法としていくつかのプラグインが利用可能である。中でも代表的なものにDADA2とDeblurがあり、本演習ではDADA2を使用する。ちなみに2025年2月21日時点で、DADA2論文（Callahan et al., 2016, _Nature Methods_）の被引用数は26,454、Deblur論文（Bokulich et al., 2013, _Nature Methods_）の被引用数は4,153である。DADA2は、以下のようにデータの品質管理を一括して実行し、信頼性の高い配列データを生成する。

* quality filtering: Quality scoreに基づき、信頼性の低い配列部分を除去する。
* primer trimming: PCR増幅の際に用いたプライマー配列部分を除去する。
* denoise errors: データからerror rates（ex. A2C, A2G, ...）を学習し、統計的に真のsequence variantsを抽出する。
* merge paired reads: forward readsとreverse-complemented reverse readsをmergeし、contig配列を作成する。mergeするには少なくとも12塩基のoverlapが必要（default条件）。ペアが見つからない配列、overlap領域が不十分な配列、結合部分のミスマッチが多い配列は除去される。
* remove chimeric contigs: キメラ配列（異なる生物由来の配列が人工的に結合したもの）を除去する。存在量の多い配列を親配列とみなし、検査対象の配列が2つの異なる親配列から再構成可能かを確認する。　　

QIIME2 Viewで`paired-end-demux.qzv`の"Interactive Quality Plot"を確認すると、forward, reverseともに251塩基目でQuality scoreの低下が見られることがわかる。また、"[Quick-16S™ NGS Library Prep Kit INSTRUCTION MANUAL](https://files.zymoresearch.com/protocols/_d6400_quick-16s_ngs_library_prep_kit.pdf)"を確認すると、V3-V4領域を増幅する際のプライマー配列長は、forwardが16 bp、reverseが24 bpと記載されている。これらの情報をもとにパラメータを設定し、DADA2による解析を実行しよう。

```
% qiime dada2 denoise-paired \
  --i-demultiplexed-seqs analysis/paired-end-demux.qza \
  --p-trim-left-f 16 \
  --p-trim-left-r 24 \
  --p-trunc-len-f 250 \
  --p-trunc-len-r 250 \
  --p-n-threads 2 \
  --o-representative-sequences analysis/rep-seqs.qza \
  --o-table analysis/table.qza \
  --o-denoising-stats analysis/stats.qza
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
Saved FeatureTable[Frequency] to: analysis/table.qza
Saved FeatureData[Sequence] to: analysis/rep-seqs.qza
Saved SampleData[DADA2Stats] to: analysis/stats.qza
```

DADA2の結果を確認するために、`stats.qza`を可視化しよう。

```
% qiime metadata tabulate \
  --m-input-file analysis/stats.qza \
  --o-visualization analysis/stats.qzv
```
stdout:
```
Saved Visualization to: analysis/stats.qzv
```

サーバ上にある`stats.qzv`をローカルにダウンロードし、[QIIME2 View](https://view.qiime2.org/)で`stats.qzv`の中身を眺めてみよう。

```
% scp username@remote_host:/home/username/analysis/stats.qzv ./
```

各サンプルのリード数が処理前後でどの程度変化したかを注意深く観察しよう。著しく減少している場合、以降の解析結果の信頼性に影響を与える可能性がある。その場合は、プライマー配列の残存やquality filteringの閾値が厳しすぎないかどうかなど、原因を検討する必要がある。

## FeatureTable and FeatureData summaries
次に、DADA2の出力結果として得られた`stats.qza`以外のartifactについて可視化しよう。

```
% qiime feature-table summarize \
  --i-table analysis/table.qza \
  --o-visualization analysis/table.qzv \
  --m-sample-metadata-file data/sample-metadata.tsv
```

stdout:
```
Saved Visualization to: analysis/table.qzv
```

```
% qiime feature-table tabulate-seqs \
  --i-data analysis/rep-seqs.qza \
  --o-visualization analysis/rep-seqs.qzv
```

stdout:
```
Saved Visualization to: analysis/rep-seqs.qzv
```

サーバ上にある`table.qzv`, `rep-seqs.qzv`をローカルにダウンロードし、[QIIME2 View](https://view.qiime2.org/)で確認しよう。
```
% scp username@remote_host:/home/username/analysis/table.qzv ./
% scp username@remote_host:/home/username/analysis/rep-seqs.qzv ./
```

1. `table.qzv`  
"Overview"ではデータの概要が表示される。ここでのFeatureは個々のASVを指す。"Feature Detail"では各ASVの出現頻度や検出されたサンプルが閲覧できる。

2. `rep-seqs.qzv`  
ASVのIDと対応する塩基配列の対応表が確認できる。また、各配列をNCBI core_ntデータベースに対してBLAST検索するためのリンクも提供されており、これにより検出された配列のtaxonomyを推定できる。

> **QUESTION**  
> `table.qzv`の"Feature Detail"で最もFrequencyの高いASVのtaxonomyは何か。`rep-seqs.qzv`からBLAST検索して推定しよう。

## Taxonomic analysis
In the next sections we’ll begin to explore the taxonomic composition of the samples, and again relate that to sample metadata. The first step in this process is to assign taxonomy to the sequences in our FeatureData[Sequence] QIIME 2 artifact. We’ll do that using a pre-trained Naive Bayes classifier and the q2-feature-classifier plugin. This classifier was trained on the Greengenes 13_8 99% OTUs, where the sequences have been trimmed to only include 250 bases from the region of the 16S that was sequenced in this analysis (the V4 region, bound by the 515F/806R primer pair). We’ll apply this classifier to our sequences, and we can generate a visualization of the resulting mapping from sequence to taxonomy.

ここでは、SILVA databaseに変更。GreenGenesはしばらく更新されていないが、SILVAは比較的頻繁に更新されている。ここでは機械学習で判断するが、いくつか同じ配列でBLASTをやってみて、うまくいっているか、違いは何かなどみると良い。

Recall that our rep-seqs.qzv visualization allows you to easily BLAST the sequence associated with each feature against the NCBI nt database. Using that visualization and the taxonomy.qzv visualization created here, compare the taxonomic assignments with the taxonomy of the best BLAST hit for a few features. How similar are the assignments? If they’re dissimilar, at what taxonomic level do they begin to differ (e.g., species, genus, family, …)?

参照する配列が短いため、属レベルまでは同定できるが、種レベルまでは厳しい。

```
% qiime feature-classifier classify-sklearn \
  --i-classifier data/silva-138-99-nb-classifier.qza \
  --i-reads analysis/rep-seqs.qza \
  --o-classification analysis/taxonomy.qza
```
stdout:
```
Saved FeatureData[Taxonomy] to: analysis/taxonomy.qza
```

```
% qiime metadata tabulate \
  --m-input-file analysis/taxonomy.qza \
  --o-visualization analysis/taxonomy.qzv
```
stdout:
```
Saved Visualization to: analysis/taxonomy.qzv
```

サーバ上にある`taxonomy.qzv`をローカルにダウンロードし、[QIIME2 View](https://view.qiime2.org/)で確認しよう。
```
% scp username@remote_host:/home/username/analysis/taxonomy.qzv ./
```

> **QUESTION**  
> `rep-seqs.qzv`では、各ASVの配列をNCBI core_ntデータベースに対してBLAST検索することができた。この`rep-seqs.qzv`と、今回新たに作成した`taxonomy.qzv`を使用して、いくつかのASVについて推定されたtaxonomyを比較してみよう。もし結果に違いがある場合、分類階級（species, genus, familyなど）のどのレベルから違いが生じているか確認しよう。

```
% qiime taxa barplot \
  --i-table analysis/table.qza \
  --i-taxonomy analysis/taxonomy.qza \
  --m-metadata-file data/sample-metadata.tsv \
  --o-visualization analysis/taxa-bar-plots.qzv
```
stdout:
```
Saved Visualization to: analysis/taxa-bar-plots.qzv
```

サーバ上にある`taxa-bar-plots.qzv`をローカルにダウンロードし、[QIIME2 View](https://view.qiime2.org/)で確認しよう。
```
% scp username@remote_host:/home/username/analysis/taxa-bar-plots.qzv ./
```

Taxonomic LevelをLevel 6 (genus) にして眺めてみよう。CSV形式でDownloadするとリード数の詳細が閲覧できるので、それも確認しよう。

> **QUESTION**  
> 1. ZymoBIOMICS Microbial Community DNA Standardでは、8種類の細菌 (_Listeria monocytogenes_, _Pseudomonas aeruginosa_, _Bacillus subtilis_, _Escherichia coli_, _Salmonella enterica_, _Lactobacillus fermentum_, _Enterococcus faecalis_, _Staphylococcus aureus_) がそれぞれ12%ずつ、および2種類の真菌 (_Saccharomyces cerevisiae_, _Cryptococcus neoformans_) が2%ずつ含まれている。シーケンス結果（"ZymoBIOMICS-standard"）から、各細菌種が理論値通りの割合で検出されているか。なお、真菌は16S rRNA gene amplicon sequencing解析では検出されないため、結果に含まれていないはずである。また、予期せぬ微生物種の混入はないか。
> 2. ササコナフキツノアブラムシからどのような細菌が検出されたか。また、アブラムシの発達段階 (age) やカースト (caste) による細菌叢の違いはあるか。

ちなみに、"Citations"タブを確認すると、これまでの解析で引用すべき論文のリストが閲覧できる。また、"Provenance"タブを確認すると、これまでの解析の流れを追える。

# References
## Web links
* QIIME2: https://qiime2.org/