---
title: "R言語で立体を描く"
emoji: "⛲"
type: "tech"
topics: ["r", "ggplot", "ggplot2"]
published: true
---

これは[R言語 Qiita Advent Calendar 2026](https://qiita.com/advent-calendar/2026/rlang)の10日目の記事です。2026年に見つけておもしろいと思ったパッケージを使いながら「R言語らしい」書き方で立体を描画してみます。

## ggcubeで等値面を描く

[matthewkling/ggcube](https://github.com/matthewkling/ggcube)は、ggplot2っぽい記法で3次元のグラフを描くことができるパッケージです。v0.1.0は2026年5月ころにリリースされており、この記事を書いている時点ではv0.3.0がCRANに公開されています。

ggcubeと[orijitghosh/ggsketch](https://github.com/orijitghosh/ggsketch/)は、今年個人的にとくにおもしろいと感じたパッケージです。使い方はここでは詳しく紹介しないので、気になった人はそれぞれのパッケージのマニュアルを読んで確認してください。

さて、まだCRANにはリリースされていないのですが、ggcubeの開発版（v0.3.0.9000）では[Volumes](https://matthewkling.github.io/ggcube/articles/volumes.html)を描けるようないくつかのgeometryが追加されています。

従来から`ggcube::geom_surface_3d()`などを使うと、(x, y) の各組に対応するzの値が一つだけであるような曲面（surfaces）を描画することができたのですが、新しく追加されている`ggcube::geom_isosurface_3d()`などを使うと、(x, y) に対応するzの値が複数あるような等値面（isosurfaces）を描画することができます。

たとえば、次のような感じです。

```r
library(ggcube)

sd_sphere <- \(x, y, z, r = 4) {
  sqrt(x^2 + y^2 + z^2) - r
}

s <- seq(-6, 6, length.out = 40)
dat <-
  tidyr::expand_grid(x = s, y = s, z = s) |>
  dplyr::mutate(
    v = sd_sphere(x, y, z, r = 4) +
      0.4 * sin(x * 4) * sin(y * 4) * sin(z * 4)
  )

ggplot(dat) +
  geom_isosurface_3d(
    aes(x, y, z, value = v),
    fill = "green",
    levels = 0,
    inside = "below",
    cull_backfaces = TRUE
  ) +
  coord_3d(scales = "fixed") +
  labs(title = "Waved Sphere")
```

![凸凹した球](https://static.zenn.studio/user-upload/400c6c547216-20261202.png)

「モヤっとボール」のような（伝わらなかったらごめんね）デコボコした立体が描画されました。等値面というのは、イメージとしてはこういったものです。もうすこし丁寧に言うと、3次元空間上にあるスカラー場のうち、同じ値を持つ点群から取り出した面くらいの意味だろうと思います。

上のコードでは、`geom_isosurface_3d(levels = 0)`としているので、`value`が0になっている点から等値面を描き出しています。点群からメッシュをつくっている手法はマーチングキューブ法というやつで、実装としては[shwilks/rmarchingcubes](https://github.com/shwilks/rmarchingcubes)が使われているようです。

## SDF（Signed Distance Function）

ggcube v0.3.0.9000には、`geom_function_3d()`の等値面バージョンである`geom_isofunction_3d()`も追加されています。これを使いながら、もうすこし遊んでみましょう。

先ほど書いた`sd_sphere()`は、SDF（Signed Distance Function）と呼ばれるものです。SDFというのは、空間内の任意の座標 (x, y, z) を受け取って、図形の表面までの符号付き距離を返す関数のことをいいます。

SDFのおもしろいところは、二つのSDFの計算結果について単純な数値演算をすることによって、立体どうしのブーリアン演算をおこなうことができる点です。

```r
library(patchwork)

lim <- 6

gp1 <-
  ggplot() +
  geom_isofunction_3d(
    fun = \(x, y, z) {
      a <- sd_sphere(x - 2, y, z, r = 2.4)
      b <- sd_sphere(x + 2, y, z, r = 2.4)
      pmin(a, b)
    },
    xlim = c(-lim, lim),
    ylim = c(-lim, lim),
    zlim = c(-lim, lim),
    n = 30,
    fill = "dodgerblue",
    cull_backfaces = TRUE
  ) +
  coord_3d(scales = "fixed") +
  labs(title = "Union")

gp2 <-
  ggplot() +
  geom_isofunction_3d(
    fun = \(x, y, z) {
      a <- sd_sphere(x - 2, y, z, r = 2.4)
      b <- sd_sphere(x + 2, y, z, r = 2.4)
      pmax(a, b)
    },
    xlim = c(-lim, lim),
    ylim = c(-lim, lim),
    zlim = c(-lim, lim),
    n = 30,
    fill = "hotpink",
    cull_backfaces = TRUE
  ) +
  coord_3d(scales = "fixed") +
  labs(title = "Intersection")

gp3 <-
  ggplot() +
  geom_isofunction_3d(
    fun = \(x, y, z) {
      a <- sd_sphere(x - 2, y, z, r = 2.4)
      b <- sd_sphere(x + 2, y, z, r = 2.4)
      pmax(a, -b)
    },
    xlim = c(-lim, lim),
    ylim = c(-lim, lim),
    zlim = c(-lim, lim),
    n = 30,
    fill = "orange",
    cull_backfaces = TRUE
  ) +
  coord_3d(scales = "fixed") +
  labs(title = "Difference")

(gp1 | gp2 | gp3)
```

![SDFのブーリアン演算](https://static.zenn.studio/user-upload/1a1ba466fb83-20261202.png)

これだけだと「だから何？」という感じですが、この性質を使うと、たとえば次のように、「モヤっとボール」から互いに直交する円柱をくりぬくといった操作を比較的簡単に記述することができます。

```r
ggplot() +
  geom_isofunction_3d(
    fun = \(x, y, z) {
      v <- sd_sphere(x, y, z, r = 4) +
        0.4 * sin(x * 4) * sin(y * 4) * sin(z * 4)
      c1 <- sqrt(x^2 + y^2) - 1.6
      c2 <- sqrt(y^2 + z^2) - 1.6
      c3 <- sqrt(z^2 + x^2) - 1.6
      pmax(v, -c1, -c2, -c3)
    },
    xlim = c(-lim, lim),
    ylim = c(-lim, lim),
    zlim = c(-lim, lim),
    n = 40,
    fill = "green",
    cull_backfaces = FALSE
  ) +
  coord_3d(scales = "fixed") +
  labs(title = "くりぬかれたモヤっとボール")
```

![くりぬかれた球](https://static.zenn.studio/user-upload/b93941be0f01-20261202.png)

何だかわかりづらいですが、どうやらそれらしい構造が描けていることがわかります。

## マンデルバルブ

この調子でいろいろなSDFを描きまくっていってもよいのですが、もうすこし違ったことをしてみましょう。マンデルバルブ（Mandelbulb）という有名な3次元フラクタル構造を描いてみます。

マンデルバルブは、マンデルブロ集合の計算からヒントを得て考案されたという、デコボコしたこぶが複雑に連なったような何とも説明しがたい形状をした塊です。マンデルブロ集合というのは、次の画像のようなやつですね。

![マンデルブロ集合](https://static.zenn.studio/user-upload/cd886fa56088-20261202.png)

もっとも、マンデルバルブは、考えられうるマンデルブロ集合の自然な拡張のひとつとして考案されたというだけで、両者にすごく深遠な数学的な関わりがあるわけではないっぽいです。何なのかは私には説明できないので、興味がある人は自分で調べてください。

3次元空間上にある任意の点からマンデルバルブの表面までの距離は、次の距離推定関数（Distance Estimators, DEs）によって計算できます。

$$d \approx \frac{r \log r}{2dr}$$

ここで`dr`は反復計算と並行して更新する微分（勾配）に相当する量です。なお、これはSDFとは違うもので、図形の内部の点から計算しても負の距離になるわけではありません。といっても、なぜこれで距離推定になるのかは私には理解できていないので、興味がある人はコードと照らしながら自分で調べて察してください。

実際にマンデルバルブの距離推定をRコードとして書くと、次のような感じになります。

:::details マンデルバルブの距離推定関数
```r
mandelbulb_impl <- \(x, y, z, power, iterations) {
  declare(
    type(x = double(n)),
    type(y = double(n)),
    type(z = double(n)),
    type(power = double(1)),
    type(iterations = integer(1))
  )
  out <- numeric(length(x))
  pi_c <- acos(-1.0)

  declare(parallel())
  for (i in seq_along(x)) {
    a <- x[i]
    b <- y[i]
    c <- z[i]

    dr <- 1.0
    out[i] <- 0.0

    for (j in seq_len(iterations)) {
      r <- sqrt(a * a + b * b + c * c)

      if (r > 2.0) {
        break
      }

      if (r > 0.0) {
        theta <- acos(max(-1.0, min(1.0, c / r)))

        # atan2(b, a) の代用
        phi <- 0.0
        if (a > 0.0) {
          phi <- atan(b / a)
        } else if (a < 0.0) {
          phi <- atan(b / a)
          if (b >= 0.0) {
            phi <- phi + pi_c
          } else {
            phi <- phi - pi_c
          }
        } else if (b > 0.0) {
          phi <- pi_c / 2.0
        } else if (b < 0.0) {
          phi <- -pi_c / 2.0
        }

        dr <- power * r^(power - 1.0) * dr + 1.0

        rr <- r^power
        theta <- theta * power
        phi <- phi * power

        a <- rr * sin(theta) * cos(phi) + x[i]
        b <- rr * sin(theta) * sin(phi) + y[i]
        c <- rr * cos(theta) + z[i]
      } else {
        a <- x[i]
        b <- y[i]
        c <- z[i]
      }
    }
    r <- sqrt(a * a + b * b + c * c)

    if (r > 2.0) {
      out[i] <- 0.5 * log(r) * r / dr
    }
  }
  out
}

mandelbulb <- quickr::quick(mandelbulb_impl)
```
:::

ここでは`quickr::quick()`を使っているために`declare()`といったコードが混ざっています。

[t-kalinowski/quickr](https://github.com/t-kalinowski/quickr)は、こんな感じで使うことによって、Rで書いた関数をFortranコードに変換してコンパイルできるようにするRパッケージです。R言語がインストールされている環境にはgfortranもあることが普通なので（WindowsならRtoolsに同梱されているはず）、quickrを使えば、特別な準備をせずとも、素朴なRコードを手軽に高速化することができます。

これを使って、先ほどまでと同じように等値面を描いてみると、次のようになります。何とも説明しがたいですが、何だかデコボコしていますね。

```r
ggplot() +
  geom_isofunction_3d(
    fun = \(x, y, z) {
      mandelbulb(x, y, z, power = 8.0, iterations = 16L) - .005
    },
    xlim = c(-1.5, 1.5),
    ylim = c(-1.5, 1.5),
    zlim = c(-1.5, 1.5),
    n = 80,
    fill = "purple",
    cull_backfaces = TRUE
  ) +
  coord_3d(scales = "fixed")
```

![マンデルバルブ](https://static.zenn.studio/user-upload/b34eef2057dd-20261202.png)

## アニメーション

ここまでは、いずれもスカラー場の中でも値が0である点から等値面をつくり、何らかの立体を描いていました。`geom_isofunction_3d()`は明示的に指定しないと`geom_isofunction_3d(levels = 0, inside = "below")`がデフォルトであり、これらの指定を省略していたケースでも値が0である点からメッシュがつくられていたことになります。

でも、マーチングキューブが要求しているのはスカラー場なのですから、これって別に0以外の値をとる点からでも等値面を描くことはできるわけですよね。それでは、`levels`の値を変化させながら等値面をプロットすることを繰り返して、一連のプロットからアニメーションを作ってみたら、いったいどんな見た目になるでしょうか？

やってみましょう。さっきのマンデルバルブについて、次のように`levels`の値を変化させてみます。

```r
cap <- ragg::agg_capture(960L, 720L)

s <- seq(.26, 0, length.out = 6)

imgs <- purrr::imap_chr(s, \(lv, idx) {
  gp <-
    ggplot() +
    geom_isofunction_3d(
      fun = \(x, y, z) {
        mandelbulb(x, y, z, power = 8.0, iterations = 16L) - .005
      },
      xlim = c(-1.5, 1.5),
      ylim = c(-1.5, 1.5),
      zlim = c(-1.5, 1.5),
      levels = lv,
      n = 60,
      fill = "purple",
      cull_backfaces = TRUE
    ) +
    coord_3d(scales = "fixed") +
    theme_void()

  print(gp)

  fp <- file.path(tempdir(), sprintf("%04d.png", idx))
  cap(native = TRUE) |>
    png::writePNG(fp)
  fp
}, .progress = TRUE)

dev.off()

# rasengan, aznyanは自作パッケージ
# rasengan::pingpong(1:5) は`1 2 3 4 5 4 3 2 1`を返す
# 手もとで試すならgifskiとかで代用して大丈夫です
aznyan::write_animation(rasengan::pingpong(imgs), "bulb-anim.webp", delay = 1/6)
```

結果はこんな感じです。キモくてかわいいですね。

![等値面の水準を変化させたアニメーション](https://static.zenn.studio/user-upload/2ac13d4f5ac4-20261202.webp)

## まとめ

この記事では、開発版の`ggcube::geom_isofunction_3d()`などを使って、ggplot2風な「R言語らしい」書き方でいくつかの立体を描いてみました。

もちろん、こうした立体を描くことだけが目的ならば、もっと綺麗に・便利に描ける手段はほかにいくらでもあります。それをあえて`ggcube::geom_isofunction_3d()`で描いてみることのメリットを考えるなら、ggplot2風な書き方で比較的シンプルに書けるという点が大きいかもしれません。

たとえば、Tanglecubeを描いてみようなどと考えたとき、ggcubeがあれば、

```r
library(ggcube)

ggplot() +
  geom_isofunction_3d(
    fun = \(x, y, z) {
      x^4 + y^4 + z^4 -
        5 * (x^2 + y^2 + z^2) + 11.8
    },
    xlim = c(-6, 6),
    ylim = c(-6, 6),
    zlim = c(-6, 6),
    n = 40,
    fill = "navy",
    cull_backfaces = TRUE
  ) +
  coord_3d(scales = "fixed")
```

基本的にはこれだけでよいわけです。インタラクティブに操作しながら形を確認したりするのには向いていませんが、とりあえず描いてみるぶんには手軽で便利そうだと思います。

最後に一点だけ注意点に触れておくと、今の時点でのggcubeの等値面を描く関数群は、メッシュが「裏面」を向いている判定をする処理が比較的重いようで、渡されるメッシュの数が増えたときに描画されるまでに非常に時間がかかることがあります。そのあたりについては、格子点の数をいきなり増やしすぎないといった注意が必要そうです。

そのあたりも含め、これからいろいろと改善されたり新機能が追加されたりするかもしれません。ggcubeの今後の開発の動向に注目したいところです。
