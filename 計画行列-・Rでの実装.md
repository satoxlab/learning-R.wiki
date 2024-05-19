計画行列は、実験の構造や条件を数学的に表現し、モデルに反映させるための下地となります。計画行列（デザイン行列、設計行列とも呼ばれる）は、生物学における解析では各サンプルの実験条件や処理群などを説明するために用いることができます。以下にデザイン行列の作成について詳しく説明します。

### 計画行列とは

計画行列は、行がサンプル、列が条件を表す行列で、0と1で表現されます。各サンプルにおいて、その条件を有するか（その係数をモデルで推定するか）を1、有しない場合には0と指定し、実験の構造を表現します。この行列は、線形モデルや一般化線形モデルのモデルフィッティングに不可欠です。

---

では、遺伝子発現解析での線形モデルを用いた解析を例に、計画行列について解説します：
以下はあるqPCRデータをグラフにしたものです。この実験では3つの遺伝子型のサンプル（Control, strain1, strain2) を３回の反復実験(replicate 1, 2, 3)で測定データを取得しています。

![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 002](https://github.com/satoxlab/learning-R/assets/66337673/ab1e3cb0-cf62-4ad2-b75b-e5c4ef603025)

controlとstrain1, controlとstrain2では測定値の平均に違いがありそうですが、t検定で検定してみると

![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 003](https://github.com/satoxlab/learning-R/assets/66337673/5518eaa0-8f4a-4e2f-bca4-c0d7f52b8550)

これらのサンプルの間には統計的に有意な違いはなさそうです（p=0.2456, 0.1011)。
もう少し測定値の傾向について掘り下げてみましょう。以下はreplicateを配置し、グラフを描画し直しました。
各replicate内に遺伝子型で同様な発現量の差の傾向がありそうですが、replicate間でそれらの傾向（３遺伝子型の測定値）が上下していることも傾向として読み取れます。
では、このような場合にt検定（genotype一要因での平均値の差の検定）から、遺伝子型とreplicateの両方を考慮したデータ解析はできないでしょうか。
このような場合に__線形モデル__を用いたデータの構造の説明を試みます。

![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 005](https://github.com/satoxlab/learning-R/assets/66337673/a8dde295-215d-4c31-95f6-9cc41f93feff)

各遺伝子型によって影響をうける発現量の「真の値」（母平均）を $bar{x}$ とすると、replicate1の測定値 $x_1$ は
$$
x_1 = bar{x} + (x_1 - bar{x})
$$
と表すことができます。




![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 006](https://github.com/satoxlab/learning-R/assets/66337673/9d1260bd-730d-4818-b839-6bf20c8c49e5)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 007](https://github.com/satoxlab/learning-R/assets/66337673/5d10e203-5d7f-463c-98af-c728d06c3c78)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 008](https://github.com/satoxlab/learning-R/assets/66337673/43a5e225-b5a8-4a97-a1d0-b9b0bcc1d9a0)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 009](https://github.com/satoxlab/learning-R/assets/66337673/77969a85-d5d7-4441-a1f1-3fe80c31bfd6)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 010](https://github.com/satoxlab/learning-R/assets/66337673/8818dc7e-35c9-4a95-8a18-7fc7ba7c0357)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 011](https://github.com/satoxlab/learning-R/assets/66337673/5cd87725-050d-4439-845b-ed20cd07ac20)


![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 012](https://github.com/satoxlab/learning-R/assets/66337673/5bb91684-eb3d-4107-96cf-8c249fe67920)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 013](https://github.com/satoxlab/learning-R/assets/66337673/e96787d9-6a40-444a-8c8f-ca8e1dfbc79c)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 014](https://github.com/satoxlab/learning-R/assets/66337673/f15645c1-9072-401a-89bb-973faaaf6c86)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 015](https://github.com/satoxlab/learning-R/assets/66337673/021983d5-71b3-4eea-9935-e5c613ca2185)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 016](https://github.com/satoxlab/learning-R/assets/66337673/0f84ba55-4f62-4112-b1a5-3e868d3d3b8f)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 017](https://github.com/satoxlab/learning-R/assets/66337673/d32ce94b-cba2-467f-8278-460b1cad7419)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 018](https://github.com/satoxlab/learning-R/assets/66337673/68fad3ec-0041-448c-9ed9-0d0510f2fc00)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 019](https://github.com/satoxlab/learning-R/assets/66337673/e0531942-9174-4fa1-8c2e-fe18a5e17150)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 020](https://github.com/satoxlab/learning-R/assets/66337673/366687a6-601d-4166-9fe2-3cada3300a9e)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 021](https://github.com/satoxlab/learning-R/assets/66337673/fbc3e22b-ae3e-43ba-ac8f-7f0c09dc95fb)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 022](https://github.com/satoxlab/learning-R/assets/66337673/0f240e95-7da9-47f9-abf1-9b23ae93e1c8)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 023](https://github.com/satoxlab/learning-R/assets/66337673/d9390560-b170-4ef1-8c66-6ce10d3a94d7)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 024](https://github.com/satoxlab/learning-R/assets/66337673/ec775c24-44b8-48a0-86a6-6eac5c9a1280)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 025](https://github.com/satoxlab/learning-R/assets/66337673/2f27f5ee-c1ba-4118-9a93-5b92798048bb)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 026](https://github.com/satoxlab/learning-R/assets/66337673/8a688003-9eae-4e05-b44c-ec90b9c9f64a)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 027](https://github.com/satoxlab/learning-R/assets/66337673/83c84455-b62f-4035-8c62-5bf72950d8d5)
![NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix 028](https://github.com/satoxlab/learning-R/assets/66337673/8a8f2172-90d6-4236-8e37-b6ba9fcf0bf3)

### 計画行列の構成

デザイン行列の各列は、実験の異なる条件や要因を表現します。例えば、処理群（コントロール、トリートメント）、時間点、バッチ効果などです。具体的には、以下のようなステップでデザイン行列を作成します。

#### 1. 実験条件の定義

まず、各サンプルの実験条件を定義します。例えば、以下のような実験デザインがあるとします。

- 3つの処理群（control、strain1, strain2）
- 各処理群に対して2つの反復（バッチ）

```
group <- factor(rep(c("control", "strain1", "strain2"), each=3))
batch <- factor(rep(1:3, 3))
```

#### 2. 計画行列の作成

`model.matrix`関数を使用して、デザイン行列を作成します。以下の例では、処理群とバッチ効果を考慮したデザイン行列を作成します。

```
design <- model.matrix(~ group + batch)
```

このデザイン行列は、以下のような形になります。

|         | Intercept | genotypestrain1 | genotypestrain2 | replicate2 | replicate3 |
| ------- | --------- | --------------- | --------------- | ---------- | ---------- |
| Sample1 | 1         | 0               | 0               | 0          | 0          |
| Sample2 | 1         | 0               | 0               | 1          | 0          |
| Sample3 | 1         | 0               | 0               | 0          | 1          |
| Sample4 | 1         | 1               | 0               | 0          | 0          |
| Sample5 | 1         | 1               | 0               | 1          | 0          |
| Sample6 | 1         | 1               | 0               | 0          | 1          |
| Sample7 | 1         | 0               | 1               | 0          | 0          |
| Sample8 | 1         | 0               | 1               | 1          | 0          |
| Sample9 | 1         | 0               | 1               | 0          | 1          |

- **Intercept**: すべてのサンプルに対して1です。モデルフィッティングを行った際には基準カテゴリ　（ここでは、controlのreplicate1)の平均を推定することを示しています。
- **genotype**: どのサンプルがどの遺伝子型に属するかを示しています。サンプルが属するgenotypeに対して1を代入しています。コントロールに対しては0です。
- **replicate**: `genotype`と同様に`replicate`に対しても同様の処理を行なっています。基準カテゴリであるreplicate1に対して0です。

### デザイン行列の使用

計画行列は、線形モデル、一般化線形モデルのフィッティング時に使用されます。`lm` 関数の場合には以下のように使用されます：
```
fm <- lm(y ~ design, data=dat)
```

edgeRでは、以下のようにして使用されます:

```
fit <- glmFit(dge, design)
```

このデザイン行列を用いることで、処理群（group）およびバッチ効果（batch）の影響をモデルに組み込み、それぞれの条件の影響を正確に評価することができます。

### 複雑なデザイン

複雑な実験デザインでは、交互作用効果や複数の要因を考慮する必要があります。例えば、時間と処理群の交互作用を考慮する場合は以下のように計画行列を作成します。

```
time 　　　　<- factor(c("T0", "T1", "T0", "T1"))
design <- model.matrix(~ group * time)
```

このデザイン行列では、
- 処理群の効果
- 時間の効果
- 処理群、時間の交互作用効果
を推定するのに使われます。
