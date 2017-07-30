# 2.1 変数と計算
数やデータに名前をつけるには、まず型名を書き、スペースをあけて名前、そして `=` のあとに値を書く。  
`int price = 300;` というプログラムは `price` という名前の整数に `300` という値を設定する。  
`Point pos = Cursor::Pos();` というプログラムは `pos` という名前の Point 型の値に、その時点でのカーソルの座標を設定する。

```cpp
# include <Siv3D.hpp>

void Main()
{
    int price = 300;
    
    Print << price;
    
    while (System::Update())
    {

    }
}
```

```cpp
# include <Siv3D.hpp>

void Main()
{
    Point pos = Point(320, 240);
    
    Print << pos;
    
    Print << pos.x;
    
    Print << pos.y;
    
    while (System::Update())
    {
        
    }
}
```

### 四則演算
`+` は足し算、`-` は引き算、`*` はかけ算、`/` は割り算の記号

```cpp
# include <Siv3D.hpp>

void Main()
{
    int price = 300;

    Print << price + 50;
    
    Print << price - 100;
    
    Print << price * 10;
    
    Print << price / 2;

    while (System::Update())
    {

    }
}
```

### 余り算
`%` は割り算の余りを計算する。`13 % 5` は 3 になる

```cpp
# include <Siv3D.hpp>

void Main()
{
    Print << 13 % 5;

    Print << 25 % 10;
    
    Print << 80 % 100;
    
    while (System::Update())
    {

    }
}
```

### かっこ
通常は `*`, `/`, `%` が優先される、順番を変えるには `( )` を使う

```cpp
# include <Siv3D.hpp>

void Main()
{
    Print << 2 + 3 * 4;
    
    Print << (2 + 3) * 4;
    
    while (System::Update())
    {

    }
}
```

### 変数の値を変える
`=` を使うと、変数に新しい値を設定できる。 
`+=` や `-=` を使うと、変数の値を増減できる。

```cpp
# include <Siv3D.hpp>

void Main()
{
    int price = 300;
    
    Print << price;
    
    price = 500;
    
    Print << price;
    
    price += 50;
    
    Print << price;
    
    price -= 450;
    
    Print << price;
    
    while (System::Update())
    {

    }
}
```

### 1 だけ足す、1 だけ引く
変数の前に `++` をつけると、値を 1 だけ増やせる。`--` をつけると 1 だけ減らせる。

```cpp
# include <Siv3D.hpp>

void Main()
{
    int count = 0;
    
    while (System::Update())
    {
        ++count;
        
        Print << count;
    }
}
```

### 変数の値を比較する
`<`, `<=`, `>`, `>=`, `==`, `!=` で値の大小や、値が同じかどうかを調べられる。

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    int count = 0;
    
    while (System::Update())
    {
        ++count;
        
        Print << count;
        
        if (count % 100 < 50)
        {
            emojiCat.drawAt(320, 240);
        }
    }
}
```

# 2.2 キーボード入力
`Key■` で特定のキーボードを示し、`.down()` (押した瞬間)、`.pressed()` (押されている), `.up()` (離された瞬間) で状態を取得できる。

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);
    const Texture emojiDog(Emoji(L"🐕"), TextureDesc::Mipped);
    
    while (System::Update())
    {
        if (KeyC.pressed())
        {
            emojiCat.drawAt(200, 240);
        }
        
        if (KeyD.pressed())
        {
            emojiDog.drawAt(400, 240);
        }
    }
}
```

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    Point pos = Point(320, 240);
    
    while (System::Update())
    {
        if (KeyUp.pressed())
        {
            pos.y -= 4;
        }
        
        if (KeyDown.pressed())
        {
            pos.y += 4;
        }
        
        if (KeyLeft.pressed())
        {
            pos.x -= 4;
        }
        
        if (KeyRight.pressed())
        {
            pos.x += 4;
        }
        
        emojiCat.drawAt(pos);
    }
}
```

# 2.3 図形を描く

### 円を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/circle.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 中心 (300, 200) 半径 150 の円を描く
        Circle(300, 200, 150).draw();
    }
}
```

### 長方形を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/rect.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 座標 (50, 100) から 幅 400, 高さ 200 の長方形を描く
        Rect(50, 100, 400, 200).draw();
    }
}
```

### 線を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/line.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 始点 (50, 400) 終点 (600, 50) の線分を描く
        Line(50, 400, 600, 50).draw();

        // 始点 (50, 200) 終点 (600, 250) 太さ 5 の線分を描く
        Line(50, 200, 600, 250).draw(5);
    }
}
```

### 三角形を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/triangle.png?raw=true" width="640" height="480">  

三角形の頂点は **時計回り** に指定する。

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 3 点 (50, 50), (600, 400), (100, 400) を頂点とする三角形を描く
        Triangle(Vec2(50, 50), Vec2(600, 400), Vec2(100, 400)).draw();
    }
}
```

`Vec2(x, y)` は `{ x, y }` とも書ける。

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 3 点 (50, 50), (600, 400), (100, 400) を頂点とする三角形を描く
        Triangle({ 50, 50 }, { 600, 400 }, { 100, 400 }).draw();
    }
}
```

### 四角形を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/quad.png?raw=true" width="640" height="480">  

四角形の頂点は **時計回り** に指定する。  
180° 以上の凹の角を含む場合は `Polygon` を使う。  

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 4 点 (200, 50), (400, 50), (600, 400), (0, 400) を頂点とする四角形を描く
        Quad({ 200, 50 }, { 400, 50 }, { 600, 400 }, { 0, 400 }).draw();
    }
}
```

### 角丸長方形を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/roundrect.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 座標 (50, 100) から 幅 400, 高さ 200, 角の半径 40 の角丸長方形を描く
        RoundRect(50, 100, 400, 200, 40).draw();
    }
}
```

### 多角形を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/polygon.png?raw=true" width="640" height="480">  

多角形の頂点は **時計回り** に指定する。  

```cpp
# include <Siv3D.hpp>

void Main()
{
    // 多角形を作成
    const Polygon star
    {
        { 0, -200 },{ 40, -60 },
        { 180, -60 },{ 75, 25 },
        { 115, 160 },{ 0, 80 },
        { -115, 160 },{ -75, 25 },
        { -180, -60 },{ -40, -60 }
    };

    while (System::Update())
    {
        // 多角形を描く
        star.draw();

        star.movedBy(3320,.draw();
    }
}
```

### 色のついた図形を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/color.png?raw=true" width="640" height="480">  

`Palette::色名`, `ColorF(r,g,b)`, `ColorF(r,g,b,a) などで色を指定する。(a は不透明度)

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // 赤い円を描く
        Circle(100, 100, 100).draw(Palette::Red);

        // オレンジの長方形を描く
        Rect(150, 100, 200, 200).draw(Palette::Orange);

        Line(50, 400, 600, 50).draw(3, ColorF(0.5, 1, 1));

        Circle(400, 400, 200).draw(ColorF(0, 0, 1.0, 0.5));
    }
}
```

### 長方形の枠を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/rect-frame.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Rect rect(100, 100, 400, 300);

    while (System::Update())
    {
        // 長方形の内側に太さ 5 の赤い枠を描く
        rect.drawFrame(5, 0, Palette::Red);

        // 長方形の外側に太さ 20 の緑の枠を描く
        rect.drawFrame(0, 20, Palette::Green);
    }
}
```

### 円の枠を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/circle-frame.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Circle circle(350, 250, 200);

    while (System::Update())
    {
        // 円の内側に太さ 5 の白い枠を描く
        circle.drawFrame(5, 0);

        // 円の外側に太さ 20 の茶色い枠を描く
        circle.drawFrame(0, 20, Palette::Brown);
    }
}
```

### 回転した長方形を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/rect-rotated.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    // 長方形
    const Rect rect(150, 200, 400, 100);

    while (System::Update())
    {
        rect.draw();

        // 45° 回転した長方形をオレンジ色で描く
        rect.rotated(45_deg).draw(Palette::Orange);
    }
}
```

### 複数の点をつないだ線を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/linestring.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    // 線を作成
    const LineString line
    {
        { 50, 100 },{ 600, 100 },
        { 50, 200 },{ 600, 200 },
        { 50, 300 },{ 600, 300 },
        { 50, 400 }
    };

    while (System::Update())
    {
        // 黄色い線を太さ 3 で描く
        line.draw(3, Palette::Yellow);
    }
}
```

### スプライン曲線を描く
<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/spline.png?raw=true" width="640" height="480">  

すべての制御点を通過する滑らかな曲線を描く。

```cpp
# include <Siv3D.hpp>

void Main()
{
    const LineString line
    {
        { 50, 50 },{ 200, 200 },
        { 400, 200 },{ 100, 400 },
        { 500, 400 }
    };

    while (System::Update())
    {
        // 線の幅 8 のスプライン曲線を描く
        line.drawCatmullRom(8);
    }
}
```

### ベジェ曲線を描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-shape/bezier.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    Bezier2 bezier2({ 100, 400 }, { 100, 250 }, { 300, 100 });

    Bezier3 bezier3({ 300, 400 }, { 400, 400 },
        { 400, 100 }, { 500, 100 });

    while (System::Update())
    {
        // 線の幅 4 の 2 次ベジェ曲線を描く
        bezier2.draw(4);

        // 線の幅 2 の 3 次ベジェ曲線をオレンジ色で描く
        bezier3.draw(2, Palette::Orange);
    }
}
```

# 2.4 画像を読み込んで描く

### テクスチャを描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-texture/draw.png?raw=true" width="640" height="480">  

画像ファイルを読み込み、描画可能な `Texture` を作成する。

```cpp
# include <Siv3D.hpp>

void Main()
{
    // テクスチャを画像ファイルからロード
    const Texture texture(L"Example/Windmill.png");

    while (System::Update())
    {
        // テクスチャを描く
        texture.draw();
    }
}
```

### 位置を変える

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-texture/pos.png?raw=true" width="640" height="480">  
`draw(x, y)` で左上の位置を指定する。`drawAt(x, y)` は中心の位置。

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture texture(L"Example/Windmill.png");

    while (System::Update())
    {
        // 位置 (100, 50) にテクスチャを描く
        texture.draw(100, 50);
    }
}
```

### テクスチャの一部だけを描く

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/Draw-texture/clip.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture texture(L"Example/Windmill.png");

    while (System::Update())
    {
        // テクスチャ内のピクセル (260, 100) から 幅 200, 高さ 220 の範囲を
        // 位置 (20, 20) に描く
        texture(260, 100, 200, 220).draw(20, 20);
    }
}
```

# 2.5 HSV カラー
HSV は、**色相（Hue）**, **彩度（Saturation）**, **明度（Value）** の 3 つの要素で色を表す方法。  

色相は赤っぽい、青っぽいといった「色あい」を表す。色相を環状に並べたものを色相環といい、赤は 0°, 黄色は 60°といったように、円上の角度で表現される。  

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/HSV/hue.png?raw=true" width="480" height="407">  

彩度は「鮮やかさ」を表す。色相が同じでも彩度が高ければ鮮やかに見え、低ければグレーに近くなる。彩度が 0 の場合は無彩色（黒、グレー、白）になる。  
明度は「明るさ」を表す。明度が高ければ明るい色に、低ければ暗い色になる。 

`HSV(h, s, v)` のそれぞれの値の範囲は以下の通り。  
範囲外の h の値は範囲内の値に変換される (380.0 → 20.0, -20.0 → 340.0)

|成分|値の範囲|
|---|---|
|h| 0.0～360.0|
|s| 0.0～1.0|
|v| 0.0～1.0|

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        int hue = Cursor::Pos().x;
    
        ClearPrint();
        
        Print << hue;
        
        Circle(200, 240, 100).draw(HSV(hue, 1.0, 1.0));
        
        Circle(400, 240, 100).draw(HSV(hue, 0.5, 1.0));
    }
}
```


# 2.6 for

- for のくりかえしの回数を決めるには、for に 3 つの設定を書く
- 3 つの設定は for (最初の設定; 続ける条件; くりかえしが終わるたびにすること)

`for` に 3 つの設定を書くことで、くりかえしの処理の回数を決めることができる。`for (;;)` の `( )` の中に、*最初の設定*; *続ける条件*;  *くりかえしが終わるたびにすること* の順番で式を書く。これらの設定を書くと、`for` の中では次のような流れでくりかえしが行われる。
```
1. 「最初の設定」
↓
2. 「続ける条件」を確認。条件を満たさなかったらくりかえしは終了
↓
3. { } の中身を実行
↓
4. 「くりかえしが終わるたびにすること」を行い、2. に戻る
```

例 1
```cpp
# include <Siv3D.hpp>

void Main()
{
    for (int i = 0; i < 5; ++i)
    {
        Print << i;
    }
    
    while (System::Update())
    {

    }
}
```

例 2
```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        for (int x = 0; x < 5; ++x)
        {
            Rect(30 + x * 50, 100, 40, 300).draw(HSV(x * 40, 1.0, 1.0));
        }
    }
}
```

例 3
```cpp
# include <Siv3D.hpp>

void Main()
{
    for (int y = 0; y < 3; ++y)
    {
        for (int x = 0; x < 5; ++x)
        {
            Print << Point(x, y);
        }
    }
    
    while (System::Update())
    {

    }
}

```

# 宿題
for と図形の描画を組み合わせて、パターン模様を作ってみよう。

例
```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        for (int y = 0; y < 10; ++y)
        {
            for (int x = 0; x < 10; ++x)
            {
                if ((x + y) % 2 == 0)
                {
                    Circle(x * 80, y * 80, 30).draw();
                }
                else
                {
                    Circle(x * 80, y * 80, 10).draw();
                }
            }
        }
    }
}
```

# 次回予告
- テキストファイルを読み込む
- 音を鳴らす
- 画像を加工する
- エフェクトを作る