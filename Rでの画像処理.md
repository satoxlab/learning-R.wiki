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
```

### 6. 画像を使った作図（論文用図の作成）
内容: 画像を使って論文用の図を作成する方法
説明: 画像を用いて、論文や報告書に使用できる高品質な図を作成する方法を学びます。

```
# 複数の画像を並べて表示
dim(img)

par(mfrow = c(1, 2))
plot(img, xlim=c(0, dim(img)[1]), ylim=c(0, dim(img)[2]), main = "Original Image")
hist(pixel_values$value, main = "Pixel Value Distribution", xlab = "Pixel Value", ylab = "Frequency")

# PDFに保存
pdf("output_image.pdf")
plot(img, main = "Original Image")
dev.off()
```

