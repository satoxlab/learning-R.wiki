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


### Rコーディングの基礎・本教材でのスタイル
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







 




 
