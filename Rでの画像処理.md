画像処理は[ImageJ/Fiji](https://imagej.net/)、Python、OpenCVを用いて行うことが多いですが、Rでも画像解析のパッケージがあり、統計解析・描画と組み合わせて使用することでデータ解析・論文執筆の作図がスムーズに行えます。

ここでは画像ファイルの読み込み、描画に加えて、輪郭抽出を例に画像を解析する例で[imager](https://github.com/asgr/imager?tab=readme-ov-file)を使ってみます。

## Imagerを使った解析例

### 1. パッケージの読み込み、テスト
```
# install.packages("imager")　 # imagerのインストールは時間がかかります。
library(imager)

# サンプル画像の読み込み
img <- load.example("parrots")
plot(img, main = "Sample Image")
```

### 2. 画像の読み込みと表示
内容: 画像ファイルの読み込み、基本的な表示方法
説明: 画像ファイルを読み込み、imagerパッケージを使って表示する方法を学びます。

```R
# 画像の読み込み
img_path <- "path/to/your/image.jpg"
img <- load.image(img_path)

# 画像の表示
plot(img, main = "Loaded Image")
```

### 3. 画像の編集（回転、リサイズ、クロップ）
内容: 画像の回転、リサイズ、クロップの方法
説明: 画像の基本的な編集方法を学びます。

```
# 画像の回転
rotated_img <- imrotate(img, angle = 90)
plot(rotated_img, main = "Rotated Image")

# 画像のリサイズ
resized_img <- resize(img, size_x = 100, size_y = 100)
plot(resized_img, main = "Resized Image")

# 画像のクロップ
cropped_img <- crop.borders(img, nx = 50, ny = 50)
plot(cropped_img, main = "Cropped Image")
```

### 4. 画像のフィルタリング（ぼかし、エッジ検出）
内容: ぼかしフィルター、エッジ検出フィルターの適用方法
説明: 画像にフィルターを適用して、ぼかしやエッジ検出を行う方法を学びます。

```
# ぼかしフィルター
blurred_img <- isoblur(img, sigma = 2)
plot(blurred_img, main = "Blurred Image")

# エッジ検出フィルター
edge_img <- imgradient(img, "xy")
plot(edge_img, main = "Edge Detected Image")
```

### 5. 画像データの統計解析
内容: ピクセル値の分布、ヒストグラムの作成
説明: 画像データを元に統計解析を行う方法を学びます。

```
# ピクセル値の分布
pixel_values <- as.data.frame(img)
summary(pixel_values$value)

# ヒストグラムの作成
hist(pixel_values$value, main = "Pixel Value Distribution", xlab = "Pixel Value", ylab = "Frequency")
``

### 6. 画像を使った作図（論文用図の作成）
内容: 画像を使って論文用の図を作成する方法
説明: 画像を用いて、論文や報告書に使用できる高品質な図を作成する方法を学びます。

```
# 複数の画像を並べて表示
par(mfrow = c(1, 2))
plot(img, main = "Original Image")
plot(blurred_img, main = "Blurred Image")

# PDFに保存
pdf("output_image.pdf")
plot(img, main = "Original Image")
dev.off()
```

### Dilation/Erosion/Opening/Closing - 数理形態学より
数理形態学は、画像解析と処理において非常に重要な役割を果たす技術です。この技術は、形状に基づく画像の構造を解析するために用いられます。数理形態学は、特定の幾何学的および位相学的性質を持つ構造要素を用いて、画像上で操作を行います。これにより、画像から有用な情報を抽出したり、画像を改善したりすることが可能になります。

数理形態学では、Minkowskiの和と差という二つの基本的な集合演算を用いて、画像中の形状を操作します。これらの演算は、形態学的な画像処理における多くの基本的な操作の基礎を形成しています。以下に、これらの演算の概念と数式を詳しく説明します。

Minkowskiの和
Minkowskiの和は、二つの集合間の幾何学的な加算を表します。画像処理の文脈では、一方の集合を画像として、もう一方を構造要素（簡単な形状の集合）として利用します。Minkowskiの和は、構造要素を画像の各点に適用し、その結果として得られる点の和集合を取ることで計算されます。

数式では、二つの集合 𝑋と 𝐵　が与えられたとき、
𝑋の各点 𝑥に対して 𝐵Bの全ての点 𝑏を加えることで、新しい集合 𝑋⊕𝐵を生成します。

$$X⊕B=⋃_{b∈B}\lbrace　x+b:x∈X\rbrace $$

この演算により、𝑋は 𝐵の形状に応じて「膨張dilation」されます。

Minkowskiの差
Minkowskiの差は、一方の集合から他方の集合を「引く」操作を表し、より厳密には、一方の集合が他方の集合によってどの程度カバーされるかを示します。これは、画像から特定の形状を削除するのに有用で、特に画像からノイズを取り除いたり、細かい構造を消去したりするのに使用されます。

数式では、𝑋から𝐵を引く操作は、𝑋の全ての点 𝑥が𝐵を𝑥から移動させた位置に含まれるような新しい集合を形成することです。

$$X⊖B=⋂_{b∈B}\lbrace　x-b:x∈X\rbrace $$

この演算により、𝑋は𝐵の形状に応じて「収縮erosion」されます。

構造要素の適用

画像処理では、Minkowskiの和と差を利用して、dilation（膨張）やerosion（収縮）といった基本的な形態学的操作を実行します。これらの操作は、特定の構造要素（例えば円や正方形など）を用いて画像上で実行され、画像の特定の特徴を強調または減少させます。

OpeningとClosing
更に複合的な操作として、openingとclosingがあります。これらはそれぞれ、erosionの後にdilationを適用し、dilationの後にerosionを適用することによって行われます。これにより、画像から小さなオブジェクトやノイズを取り除いたり（opening）、小さな穴やクラックを埋めたり（closing）することができます。

Opening: $$(X⊖B)⊕B$$
Closing: $$(X⊕B)⊖B$$

これらの操作は、画像の基本的な特性を保持しながら、より解析しやすくするために非常に有効です。数理形態学は、その計算の明快さと幾何学的直観に基づいたアプローチにより、画像処理において重要なツールとなっています。