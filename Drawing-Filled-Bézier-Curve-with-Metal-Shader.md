![](https://github.com/torus/metal-study/raw/master/metal-bezier.png)

### 概要

ベジェ曲線で囲まれた領域を塗りつぶすフラグメントシェーダ。

uv 空間上の全ての点について、その点から曲線上の全ての点までの距離を計算し、その最小値が負の値ならばその点に色をつける。

ある点から曲線の全ての点までの距離を求めると書いたけど、実際には曲線上の全ての点における接線との距離をベジェ曲線の方程式におけるパラメタ t の多項式として表し、この多項式が実根を持つかどうかを判定して色を決める。

### 実装

![](https://upload.wikimedia.org/wikipedia/commons/8/89/Bézier_3_big.svg)\
-- [Bézier curve - Wikipedia](https://en.wikipedia.org/wiki/B%C3%A9zier_curve)

ベジェ曲線は全ての t について、図の点 B で線分 R<sub>0</sub>R<sub>1</sub> と接する事実を利用する。

![Bezier curve and its tangent](https://github.com/torus/metal-study/raw/master/Bezier.png)

R<sub>0</sub> と R<sub>1</sub> を通る直線の方程式を lx + my + n = 0 とする。ある点 (x<sub>0</sub>, y<sub>0</sub>) がこの直線のどちら側にあるかは、lx<sub>0</sub> + my<sub>0</sub> + n の符号を調べれば分かる。この方程式の l、m および n の値を 4 個の制御点の座標と t の値から頑張って求める。この時ベクトル (l, m) がこの直線の法線になることを利用する。

l = l<sub>2</sub>t<sup>2</sup> + l<sub>1</sub>t + l<sub>0</sub>

と書く事にすると、

```c++
    float l2 = - (- p.y + 3 * q.y - 3 * r.y + s.y);
    float l1 = - (2 * p.y - 4 * q.y + 2 * r.y);
    float l0 = - (- p.y + q.y);
```

となる。m についても同様に

```c++
    float m2 = - p.x + 3 * q.x - 3 * r.x + s.x;
    float m1 = 2 * p.x - 4 * q.x + 2 * r.x;
    float m0 = - p.x + q.x;
```

となる。

次に n を求めたい。点 R<sub>0</sub> の座標を (u<sub>0</sub>, u<sub>1</sub>) とすると、

l(x - u<sub>0</sub>) + m(y - u<sub>1</sub>) = 0

が成り立つことから

n = - (lu<sub>0</sub> + mu<sub>1</sub>)

となる。ところで、R<sub>0</sub> の位置 (u<sub>0</sub>, u<sub>1</sub>) を t と制御点の位置ベクトル p、q、r、s を使って書くと

(1 - t)<sup>2</sup>p + 2t(1 - t)q + t<sup>2</sup>r

となり、x 座標 u<sub>0</sub> = u<sub>02</sub>t<sup>2</sup> + u<sub>01</sub>t + u<sub>00</sub> とすると

```c++
    float u02 = - p.x - 2 * q.x + r.x;
    float u01 = - 2 * p.x + 2 * q.x;
    float u00 = p.x;
```

と書ける。これを使って lu<sub>0</sub> = lu<sub>04</sub>t<sup>4</sup> + lu<sub>03</sub>t<sup>3</sup> + lu<sub>02</sub>t<sup>2</sup> + lu<sub>01</sub>t + lu<sub>00</sub> と書く事にすると、

```c++
    float lu04 = l2 * u02;
    float lu03 = l1 * u02 + l2 * u01;
    float lu02 = l2 * u00 + l1 * u01 + l0 * u02;
    float lu01 = l0 * u01 + l1 * u00;
    float lu00 = l0 * u00;
```

となる。mu<sub>1</sub> についても同様の計算をすると

```c++
    float mu14 = m2 * u12;
    float mu13 = m1 * u12 + m2 * u11;
    float mu12 = m2 * u10 + m1 * u11 + m0 * u12;
    float mu11 = m0 * u11 + m1 * u10;
    float mu10 = m0 * u10;
```

が得られる。

上記の結果を使ってある点 (x, y) からそれぞれの t におけるベジェ曲線の接線への符号付き距離は、t<sup>4</sup> + bt<sup>3</sup> + ct<sup>2</sup> + dt<sup>1</sup> + e と書けて、

```c++
    float a = - (lu04 + mu14);
    float b = (- (lu03 + mu13)) / a;
    float c = (l2 * x + m2 * y - (lu02 + mu12)) / a;
    float d = (l1 * x + m1 * y - (lu01 + mu11)) / a;
    float e = (l0 * x + m0 * y - (lu00 + mu10)) / a;
```

である。この 4 次多項式が実根を持たない (x, y) の集合がベジェ曲線で囲まれた領域である。

### 追記：凸でない場合

ベジエ曲線が凸の場合は上のように実根があるかないかだけで判定できるけど、そうでない場合はうまくいかない。上の図の接線の部分が塗りつぶすべき領域の中に入ってくるからだ。なのでこの方法はやっぱり使えないかなと思ったけど、よく考えたら計算の途中で領域についてのもっとたくさんの情報を得ているはずなので、それを可視化してみたらこんな風になった。

![non-convex case](https://github.com/torus/metal-study/raw/non-convex/non-convex.gif)

### 参考ページ

4 次方程式の解き方についてはこのページが分かりやすかったです：[４次方程式解の公式 | Fukusukeの数学めも](http://mathsuke.mods.jp/ferrari_formula/)

色をつける判定のための計算ではこちらを参考にしました：[ax^4+bx^3+cx^2+dx+e=0(a≠0)というxの4次方程式が相異なる4つの実数解をもつ... - Yahoo!知恵袋](https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q12120530007)

