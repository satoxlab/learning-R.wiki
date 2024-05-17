Rでのコーディングの基礎と研究にRを使うコツ・考え方を初めに簡単に概説しておきます。
- コーティングについてはあくまで基礎なので、詳細・発展については各自が勉強することを想定しています。この教材では初級者が実践しながらRの使い方を習得することを想定しています。
- Rの基礎をある程度網羅するにはRクックブックのレシピを参照することをお勧めします。初学者には手元にあると良い一冊です（第一版はPDFが公開されています）。

### Rを始める前に
#### 解析終了前に確認すること: `sessionInfo()`

Rで解析したらログを取りましょう。どのように解析したかだけではなく、どのバージョンのR、パッケージを使用したかも重要な情報です。
その情報を得るためのR関数が`sessionInfo`です。
実行すると、以下のような出力が得られます：
```
> sessionInfo()
R version 4.3.1 (2023-06-16)
Platform: x86_64-apple-darwin21.6.0 (64-bit)
Running under: macOS Monterey 12.2.1

Matrix products: default
BLAS:   /opt/local/Library/Frameworks/R.framework/Versions/4.3/Resources/lib/libRblas.dylib 
LAPACK: /opt/local/Library/Frameworks/R.framework/Versions/4.3/Resources/lib/libRlapack.dylib;  LAPACK version 3.11.0

locale:
[1] ja_JP.UTF-8/ja_JP.UTF-8/ja_JP.UTF-8/C/ja_JP.UTF-8/ja_JP.UTF-8

time zone: Asia/Tokyo
tzcode source: internal

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

loaded via a namespace (and not attached):
[1] compiler_4.3.1
```
Rを終了させる前に`sessionInfo()`を実行し、ログを残しましょう。再現性のある解析を行う第一歩です。
また、論文・レポートを書く際にもRを引用しなくてはなりません。引用文献としての記載情報も`citation`関数で得られます。
```
> citation()
To cite R in publications use:

  R Core Team (2023). _R: A Language and Environment for Statistical Computing_. R Foundation for Statistical
  Computing, Vienna, Austria. <https://www.R-project.org/>.

 LaTeX ユーザのための BibTeX エントリーは 

  @Manual{,
    title = {R: A Language and Environment for Statistical Computing},
    author = {{R Core Team}},
    organization = {R Foundation for Statistical Computing},
    address = {Vienna, Austria},
    year = {2023},
    url = {https://www.R-project.org/},
  }

We have invested a lot of time and effort in creating R, please cite it when using it for data analysis. See also
‘citation("pkgname")’ for citing R packages.
```

---



# Rの使い方とコーディングの基礎
下記の内容はGoogle ColaboratoryでRを使いながら試すことができます。下記のGoogle Colabリンク先のファイルを自身のGoogle driveにコピーして使用してください。
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1gTbeXpdX7k7IZ5Pw72rcsCNmU_qLnCzc?authuser=1#scrollTo=rxCiECheOA50)


## 1. Rの基本

### Rとは何か
Rは統計解析やデータ可視化に特化したプログラミング言語です。Rを使用することで、データの取り扱いや統計的分析、グラフの作成などを効率的に行うことができます。

### Rのインストールとセットアップ
Google Colaboratoryを使用することで、Rのインストールを行わずにブラウザ上でRを実行できます。Google Colaboratoryは、Googleが提供するクラウドベースのノートブック環境で、PythonだけでなくRもサポートしています。

### Google ColaboratoryでRを使用する方法
1. [Google Colaboratory](https://colab.research.google.com/)にアクセスします。
2. ノートブックの「ランタイム」メニューから「ランタイムのタイプを変更」を選択し、「R」を選択します。

## 2. Rの基本操作

### Rコンソールの使い方

Rコンソールは、即座にコードを実行するためのエリアです。以下は基本的な操作例です：

```
# 基本的な計算
2 + 2
sqrt(16)
```

### Rスクリプトの作成と実行

Rスクリプトは、複数行のコードを保存しておくためのファイルです。スクリプトファイルの拡張子は `.R` です。

```
# Rスクリプトの例
x <- 5
y <- 10
z <- x + y
print(z)
```

### コメントの使い方

コメントは `#` を使ってコード内に説明を追加するために使用します。

```
# これはコメントです
x <- 5  # 変数xに5を代入
print(x)  # xの値を表示
```

## 3. データの操作

### 変数の作成と基本データ型

Rには数値、文字列、論理値の基本データ型があります。

```
# 数値
num <- 10
print(num)

# 文字列
str <- "Hello, R!"
print(str)

# 論理値
bool <- TRUE
print(bool)
```

### ベクトル、行列、リスト、データフレームの操作

ベクトル、行列、リスト、データフレームはRの基本的なデータ構造です。

```
# ベクトルの作成
v <- c(1, 2, 3, 4, 5)
print(v)

# 行列の作成
m <- matrix(1:9, nrow=3, ncol=3)
print(m)

# リストの作成
lst <- list(name="Alice", age=25, height=160)
print(lst)

# データフレームの作成
df <- data.frame(
  name=c("Alice", "Bob", "Charlie"),
  age=c(25, 30, 35),
  height=c(160, 175, 180)
)
print(df)
```

### データのインポートとエクスポート

データのインポートとエクスポートは、Rを使って外部データファイルを読み書きするために行います。

```
# CSVファイルのインポート
df <- read.csv("data.csv")
print(df)

# CSVファイルのエクスポート
write.csv(df, "output.csv")
```

## 4. 基本的な関数と制御構造

### 基本的な関数の使い方

Rには多くの組み込み関数があります。

```
# 基本的な関数
v <- c(1, 2, 3, 4, 5)
print(mean(v))
print(sum(v))
print(length(v))
```

### 条件分岐

条件分岐は、特定の条件に基づいて異なるコードを実行するために使用します。

```
r
コードをコピーする
x <- 5

# if文
if (x > 3) {
  print("xは3より大きい")
} else {
  print("xは3以下")
}
```

### 繰り返し

繰り返し構造は、同じコードを複数回実行するために使用します。

```
# forループ
for (i in 1:5) {
  print(i)
}

# whileループ
i <- 1
while (i <= 5) {
  print(i)
  i <- i + 1
}
```

## 5. データの可視化

### 基本的なプロット

Rにはデータを視覚的に表現するための多くのプロット機能があります。

```
# ベクトルのプロット
v <- c(1, 2, 3, 4, 5)
plot(v)

# ヒストグラム
hist(v)

# 箱ひげ図
boxplot(v)
```

### ggplot2パッケージの紹介と基本的な使い方

`ggplot2` は高度なデータ可視化を可能にするパッケージです。

```
# ggplot2のインストールと読み込み
install.packages("ggplot2")
library(ggplot2)

# データフレームを使った基本的なプロット
df <- data.frame(
  name=c("Alice", "Bob", "Charlie"),
  height=c(160, 175, 180)
)

# 棒グラフの作成
ggplot(df, aes(x=name, y=height)) +
  geom_bar(stat="identity")
```

## 6. データの操作と加工

### dplyrパッケージの紹介と基本的な操作

`dplyr` はデータ操作を効率的に行うためのパッケージです。

```
# dplyrのインストールと読み込み
install.packages("dplyr")
library(dplyr)

# データのフィルタリング
df <- data.frame(
  name=c("Alice", "Bob", "Charlie"),
  age=c(25, 30, 35),
  height=c(160, 175, 180)
)

# 年齢が25より大きい行を抽出
df_filtered <- df %>%
  filter(age > 25)
print(df_filtered)

# 特定の列を選択
df_selected <- df %>%
  select(name, height)
print(df_selected)
```

### データの整形と結合

データの整形と結合は、複数のデータセットを組み合わせて新しいデータセットを作成するために使用します。

```
# データフレームの作成
df1 <- data.frame(
  id=c(1, 2, 3),
  name=c("Alice", "Bob", "Charlie")
)

df2 <- data.frame(
  id=c(1, 2, 3),
  age=c(25, 30, 35)
)

# データの結合
df_combined <- merge(df1, df2, by="id")
print(df_combined)
```

## 7. 統計解析の基礎

### 基本的な統計関数

Rには多くの統計関数が組み込まれています。

```
# データフレームの作成
df <- data.frame(
  name=c("Alice", "Bob", "Charlie"),
  age=c(25, 30, 35)
)

# 基本的な統計関数
print(mean(df$age))
print(sd(df$age))
print(cor(df$age, df$height))
```

### t検定、カイ二乗検定、相関分析の実施

基本的な統計検定を実施します。

```
# t検定の実施
t.test(df$age, mu=30)

# カイ二乗検定の実施
chisq.test(table(df$name, df$age))

# 相関分析の実施
cor(df$age, df$height)
```

## 8. モデルの作成と評価

### 線形回帰モデルの作成と評価

線形回帰モデルを作成し、その結果を評価します。

```
# データフレームの作成
df <- data.frame(
  age=c(25, 30, 35, 40, 45),
  height=c(160, 170, 175, 180, 185)
)

# 線形回帰モデルの作成
model <- lm(height ~ age, data=df)
summary(model)

# 回帰直線のプロット
plot(df$age, df$height)
abline(model, col="red")
```

### ロジスティック回帰モデルの作成と評価

ロジスティック回帰モデルを作成し、その結果を評価します。

```
# データフレームの作成
df <- data.frame(
  age=c(25, 30, 35, 40, 45),
  height=c(160, 170, 175, 180, 185),
  over_30=c(0, 1, 1, 1, 1)
)

# ロジスティック回帰モデルの作成
logistic_model <- glm(over_30 ~ height, data=df, family=binomial)
summary(logistic_model)
```

## 9. Rのコーディングルールとベストプラクティス

### コーディングスタイルガイドライン

Rのコーディングルールに従って、読みやすいコードを書くことが重要です。

```
# 適切なインデントとコメント
x <- 5  # 変数xに5を代入
if (x > 3) {
  print("xは3より大きい")
}
```

### デバッグとエラーハンドリング

Rにはデバッグやエラーハンドリングのためのツールがあります。

```
# デバッグの例
debug(lm)
model <- lm(height ~ age, data=df)
undebug(lm)

# tryCatchを使ったエラーハンドリング
result <- tryCatch({
  log(-1)
}, warning = function(w) {
  print("Warning message")
}, error = function(e) {
  print("Error message")
})
```




### Rコーディングのtips
#### 代入 `<-`、`=`、`<<-`
Rで各種の計算をする過程で「変数」に「代入」して計算していきます。
```
> a <- 3
> a
```
と２行のコードを実行すると
```
[1] 3
```
と表示されます。これらは
```
a <- 3
```
で ３を`a`に代入し、
```
a
```
として、`a` の中身、つまり３を表示しました。ここでは変数名を`a`としましたが、`b`でも`result`でも何でもいいですが、Rですでに定義されている[「予約語」](https://stat.ethz.ch/R-manual/R-devel/library/base/html/Reserved.html)以外にしてください。予約語を上書きしてしまうと、Rをマニュアル通りには使えなくなります。

Rでの代入に使える記号は
* <- 
* ->
* =
* <<-
があります。

`<-`は上記の例で示した通り、代入される変数を`<-`の左側、代入する値、計算式等を右側に書きます。 
`->`は`<-`の逆、代入される変数が`<-`の右側、代入する値、計算式等を左側に書きます。 例、` 3 -> a`。  この記法も可能ですが、本教材では使わないルールにしています。
`=`は`<-`と結果は変わりません。Rを使用する上では`->`も`=`も（`<-`も）どれを使うのも自由ですが、__本教材では__
* `<-`はプログラム中で複数回の代入（中身の書き換え）を想定している変数への代入に使います。
* `=`はプログラム中で一度きりの代入を想定している変数への代入に使います。
* `<<-`は「グローバル変数」として定義、代入する際に使用します。

`<<-`も代入される変数を`<<-`の左側、代入する値、計算式等を右側に書きますが、`<-`とは違う動作があります。Rで「スコープ」、「クロージャー」と呼ばれる仕様に関係があります。詳細は追って解説しますが、Rの文法で定義されている階層性に関係があります。具体例をまず示します。
```
a <- 3
a
a <- 5
a

a_function <- function(x){
  a <- x + 1
  return(a)
}

a_function(1) 
a
```
は、初めに`a`に3、その次に５を代入し、その後の`a_function`への関数の代入を行い、それらの計算結果を示しています。ここではある計算を行う関数を定義するコード
```
function(x){
  a <- x + 1
  return(a)
}
```
が`function(){ 計算式 }`とブラケット`{}`で囲まれています。関数定義におけるこのブラケットに囲まれている部分は外部とは変数名を共有しません。ですので、
関数内`a <- x + 1`の`a`は
```
a <- 3
a
a <- 5
a
```
の`a`とは同じではありません。よって、関数外で定義されている`a`の中身は関数内の`a`に影響されません。
Google Colabで確認してみましょう。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1tUD12lh56hg7tNkMkas9PHvv4MyMmfiY?ouid=108421078996824996223&usp=drive_link)



