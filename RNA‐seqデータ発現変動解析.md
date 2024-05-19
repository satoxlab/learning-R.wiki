# edgeRを使ったRNA-seqデータ解析の教材

## 1. イントロダクション
- RNA-seq解析の概要
- edgeRの紹介と適用範囲
- 必要な前提知識（Rの基礎、統計学の基礎）

## 2. データの準備
- サンプルデータの入手方法
- 生データの前処理（品質評価、トリミング）
- データのインポートと整形

```r
library(edgeR)
raw_counts <- read.delim("path/to/counts.txt", row.names = 1)
group <- factor(c("Control", "Control", "Treatment", "Treatment"))
dge <- DGEList(counts = raw_counts, group = group)
```

## 3. 基本的なRNA-seq解析の流れ

### 3.1 データの正規化

RNA-seqデータ解析では、サンプル間の比較を行うためにデータの正規化が必要です。これは、ライブラリサイズやサンプル間のシステムバイアスを補正するためです。edgeRでは、TMM（Trimmed Mean of M-values）法を使用してデータを正規化します。

**背景知識**

- **ライブラリサイズの違い**：異なるサンプル間でシークエンスされたリード数が異なるため、これを補正する必要があります。
- **システムバイアスの補正**：RNA抽出やシークエンシングプロセスにおけるバイアスを考慮。

**実行手順**

```
# DGEListオブジェクトの作成
raw_counts <- read.delim("path/to/counts.txt", row.names = 1)
group <- factor(c("Control", "Control", "Treatment", "Treatment"))
dge <- DGEList(counts = raw_counts, group = group)

# 正規化
dge <- calcNormFactors(dge)
```

### 3.2 分散の推定とモデルフィッティング

RNA-seqデータはカウントデータであり、通常の正規分布ではなく、負の二項分布に従うと仮定されます。edgeRでは、分散の推定とGLM（Generalized Linear Model）を用いたモデルフィッティングを行います。

**背景知識**

- **カウントデータの特性**：RNA-seqデータはリードカウントの形で得られるため、ポアソン分布や負の二項分布が適用されます。
- **GLMの概念**：GLMは、カウントデータの解析に適した統計モデルです。

**実行手順**

```
# 実験デザインの定義
design <- model.matrix(~ group)

# 分散の推定
dge <- estimateDisp(dge, design)

# GLMフィッティング
fit <- glmFit(dge, design)
```

### 3.3 発現変動遺伝子の検出

発現変動遺伝子（DEG）の検出は、RNA-seq解析の主要な目的の一つです。edgeRでは、対数尤度比検定（LRT）を使用してDEGを特定します。

**背景知識**

- **発現変動解析**：条件間で発現レベルが有意に異なる遺伝子を検出するプロセス。
- **対数尤度比検定**：2つのモデルのフィットの良さを比較するための統計的手法。

**実行手順**

```
# 発現変動解析
lrt <- glmLRT(fit, coef = 2)

# 結果の表示
topTags(lrt)
```

### 3.4 結果の可視化

解析結果を視覚的に確認することは、結果の解釈を助ける重要なステップです。edgeRでは、MDSプロットやBCVプロットを用いてデータを可視化できます。

**背景知識**

- **MDSプロット**：サンプル間の類似性を視覚的に表現するプロット。
- **BCVプロット**：生物学的な変動係数（BCV）を可視化するプロット。

**実行手順**

```
# MDSプロット
plotMDS(dge)

# BCVプロット
plotBCV(dge)
```

## 4. 詳細な解析手法

- **マルチファクター解析**：複数の要因を考慮した解析方法。

```
design <- model.matrix(~ 0 + group + batch)
dge <- estimateDisp(dge, design)
fit <- glmFit(dge, design)
lrt <- glmLRT(fit, coef = 2)
```

- **結果の可視化**：基本的なプロットの作成。

```
plotMDS(dge)
plotBCV(dge)
```

## 5. 実践的な解析例

- **実データ解析**：公開データを使ったステップバイステップの解析例。
- **結果の解釈**：生物学的な意義のある解釈の仕方。

## 6. 高度なトピック

- **経路解析と機能的注釈**：GO解析やKEGGパスウェイ解析の方法。
- **RNA-seq解析のベストプラクティス**：再現性、データ管理、報告書の書き方。




