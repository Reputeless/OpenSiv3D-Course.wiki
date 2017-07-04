# 1.1 C++ とは
- C++ (シープラスプラス) は、デンマークのコンピュータ科学者 Bjarne Stroustrup（ビャーネ・ストラウストラップ）によって、C 言語を改良して開発されたプログラミング言語
- 時代に合わせて改良が重ねられ、今では世界中のコンピューターやスマートフォン、ゲーム機や家電、工場や研究所で使われている本格的なプログラミング言語の 1 つ
- 最近登場している新しいプログラミング言語にも、C++ と構造が似ていたり、文法が共通していたりするものが多い (C# など)

### C++ で作られている主なプロダクト
#### 🖥 大規模ソフトウェア
Windows や Android などの OS, Google Chrome などの Web ブラウザ, Photoshop などのメディア処理アプリケーション

#### 🎮 エンタテインメント
多くのコンシューマゲーム、 Unity などのゲームエンジン、メディアアート

#### 🔬 科学・産業
データベース (MySQL), 機械学習 (TensorFlow)、シミュレーションソフトウェア、ビットコイン

# 1.2 Siv3D / OpenSiv3D とは
音や画像を使ったプログラムや，マイク，Web カメラ，Kinect などさまざまなデバイスを使ったアプリケーションを，シンプルな C++ コードで開発できるフレームワーク。

<img src="https://github.com/Siv3D/Siv3D-kun/blob/master/1/earth.png?raw=true"><br>
マスコットキャラクター: Siv3D くん

Siv3D は 2008 年から開発されている Windows 専用のフレームワーク、OpenSiv3D は 2016 年から開発されているクロスプラットフォームな次世代 Siv3D である。OpenSiv3D はまだ Siv3D の 15% ほどの機能しか移植されていないが、便利な新機能も多く、学習しやすい。

#### 哲学
- コンピュータが実現するあらゆることを Siv3D のプログラムだけで表現できる
- なるべく短いコードで、やりたいことを実現できる

#### 類似するもの
Processing, openFrameworks, Cinder, libGDX

# 1.3 インストールとプロジェクトの作成
#### Windows
https://github.com/Siv3D/OpenSiv3D/wiki/OpenSiv3D-SDK-for-Windows-Desktop

#### macOS
https://github.com/Siv3D/OpenSiv3D/wiki/OpenSiv3D-SDK-for-macOS

# 1.4 コードの実行
#### Windows
ビルド後、デバッグ → デバッグなしで開始

#### macOS
▶ ボタンを押す

# 1.5 サンプルコード

### ブロックくずし
<img src="https://github.com/Siv3D/File/blob/master/doc/exmaple/breakout.gif?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Size blockSize(40, 20);
    Circle ball(320, 400, 8);
    const double speed = 8.0;
    Vec2 ballSpeed(0, -speed);
    Array<Rect> blocks = Iota2D(Window::Width() / blockSize.x, 5).asArray()
        .map([=](Point p) { return Rect(p * blockSize, blockSize).moveBy(0, 60); });

    while (System::Update())
    {
        const Rect bar(Arg::center(Cursor::Pos().x, 420), 60, 10);
        ball.moveBy(ballSpeed * (System::DeltaTime() / 0.01667));

        for (auto it = blocks.begin(); it != blocks.end(); ++it)
        {
            if (it->intersects(ball))
            {
                (it->bottom().intersects(ball) || it->top().intersects(ball) ? ballSpeed.y : ballSpeed.x) *= -1;
                blocks.erase(it);
                break;
            }
        }

        if (ball.y < 0 && ballSpeed.y < 0)
        {
            ballSpeed.y *= -1;
        }

        if ((ball.x < 0 && ballSpeed.x < 0) || (Window::Width() < ball.x && ballSpeed.x > 0))
        {
            ballSpeed.x *= -1;
        }

        if (ballSpeed.y > 0 && bar.intersects(ball))
        {
            ballSpeed = Vec2((ball.x - bar.center().x) / 8, -ballSpeed.y).setLength(speed);
        }

        blocks.each([](const Rect& b) { b.stretched(-1).draw(HSV(b.y - 40)); });
        ball.draw();
        bar.draw();
    }
}
```

### ドット絵ペイント
<img src="https://github.com/Siv3D/File/blob/master/doc/exmaple/dot-artist-mono.png?raw=true" width="640" height="480">

```cpp
# include <Siv3D.hpp>

void Main()
{
    const int32 dotSize = 40;

    Grid<int32> dots(Window::Size() / dotSize);

    Graphics::SetBackground(Palette::White);

    while (System::Update())
    {
        for (auto p : step(dots.size()))
        {
            const Rect rect(p * dotSize, dotSize);

            if (rect.leftClicked())
            {
                ++dots[p] %= 4;
            }

            rect.stretched(-1).draw(ColorF(0.95 - dots[p] * 0.3));
        }
    }
}
```

### 画像ビューア
```cpp
# include <Siv3D.hpp>

void Main()
{
    // create a new empty texture
    Texture texture;

    while (System::Update())
    {
        // if some files have dropped
        if (DragDrop::HasNewFilePaths())
        {
            // retrieve file paths
            const auto items = DragDrop::GetDroppedFilePaths();

            // load the first file as a Texture
            const Texture tmp(items[0].path);

            // if succeeded
            if (tmp)
            {
                // set the new texture
                texture = tmp;

                // resize the window to be the same size as the texture
                Window::Resize(texture.size());
            }
        }

        // if the texture has content
        if (texture)
        {
            // draw
            texture.draw();
        }
    }
}
```

# 1.6 基本構造
### 最小のコード
何もウィンドウが表示されない最小のプログラム。  
```cpp
# include <Siv3D.hpp>

void Main()
{

}
```

### メインループ
`while (System::Update())` は Esc キーが押されるかウィンドウが閉じられるまで、メインループを継続する。メインループは使用しているモニタと同じ頻度で更新され、通常は 60 FPS (frames per second) である。FPS は `Graphics::SetTargetFrameRateHz()` で変更できる。
```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {

    }
}
```

### 簡易表示
`Print` に `<<` を使ってデータを送ると、それが画面に表示される。
```cpp
# include <Siv3D.hpp>

void Main()
{
    Print << L"Hello, Siv3D!";

    Print << L"1 + 1 = " << (1 + 1);

    Print << Vec2(12.3, 45.6);

    Print << Rect(100, 200, 500, 300);

    Print << DateTime::Now();

    Print << Range(1, 10);

    while (System::Update())
    {

    }
}
```

### X 座標と Y 座標
<img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/window-coord.png?raw=true" width="676" height="529"><br>
ウィンドウ内の黒い部分が画面（クライアント領域）。  
Siv3D ではクライアント領域に図形や画像を表示できる。  
クライアント領域上の位置を表す座標系は、右方向が +X , 下方向が +Y.  
特に指定しない限り、クライアント領域の大きさは 幅 640 ピクセル, 高さ 480 ピクセル。  
したがって、一番左上の座標は (0,0)、右下の座標は (639,479) になる。  
`Cursor::Pos()` を使うとマウスカーソルの座標を取得できる。
```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        ClearPrint();

        Print << Cursor::Pos();
    }
}
```

### マウスで円を動かす
```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        Circle(Cursor::Pos(), 40).draw();
    }
}
```

### 高度なプログラム
<img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/colors.gif?raw=true" width="640" height="480">

```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetBackground(Palette::White);

    double t = 0.0;

    while (System::Update())
    {
        t += System::DeltaTime();

        for (int32 i = 0; i < 36; ++i)
        {
            const double angle = i * 10_deg + t * 30_deg;

            const Vec2 pos = Circular(200, angle) + Window::Center();

            RectF(25).setCenter(pos).rotated(angle).draw(HSV(i * 10));
        }
    }
}
```

# 1.7 絵文字の描画
Siv3D で画像を表示するには「テクスチャ」を作成し、`draw()` する。  
`const Texture emoji(Emoji(L"🐈"), TextureDesc::Mipped);` で絵文字画像の「テクスチャ」を用意する。  
`const Texture` は変更しないテクスチャ型、`emoji` は変数名（自由）、`(Emoji(L"🐈"), TextureDesc::Mipped)` は🐈の絵文字で、高品質に画像を縮小できるミップマップ処理を施した画像データを作成することを示す。  
OpenSiv3D で使える絵文字一覧: https://github.com/Siv3D/OpenSiv3D/wiki/Emoji-list  
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    const Texture emojiDog(Emoji(L"🐕"), TextureDesc::Mipped);

    while (System::Update())
    {

    }
}
```

### テクスチャを描く位置
テクスチャは draw することで画面に表示できる。  
`emoji.drawAt(x, y)` で x, y の位置に絵文字を描く。  
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    const Texture emojiDog(Emoji(L"🐕"), TextureDesc::Mipped);

    while (System::Update())
    {
        emojiCat.drawAt(200, 100);

        emojiDog.drawAt(400, 400);
    }
}
```

### 画面の背景色
画面の背景色は `Graphics::SetBackground(色)` で指定する。  
色は `Palette::色名` または `ColorF(0.0, 0.6, 0.8)` のように RGB 値で作成する。

```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetBackground(ColorF(0.0, 0.6, 0.8));

    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    const Texture emojiDog(Emoji(L"🐕"), TextureDesc::Mipped);

    while (System::Update())
    {
        emojiCat.drawAt(200, 100);

        emojiDog.drawAt(400, 400);
    }
}
```

### テクスチャの拡大縮小
`emoji.resize(size).drawAt(x, y)` で絵文字をサイズ変更して描く。  
絵文字のデフォルトのサイズは 136.
```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetBackground(ColorF(0.0, 0.6, 0.8));

    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    const Texture emojiDog(Emoji(L"🐕"), TextureDesc::Mipped);

    while (System::Update())
    {
        emojiCat.resize(50).drawAt(200, 100);

        emojiDog.resize(200).drawAt(400, 400);
    }
}
```

### テクスチャの回転
`emoji.rotate(45_deg).drawAt(x, y)` で絵文字を時計回りに 45° 回転して描く。  
```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetBackground(ColorF(0.0, 0.6, 0.8));

    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    const Texture emojiDog(Emoji(L"🐕"), TextureDesc::Mipped);

    while (System::Update())
    {
        emojiCat.rotate(45_deg).drawAt(200, 100);

        emojiDog.rotate(-160_deg).drawAt(400, 400);
    }
}
```

# 1.8 マウスカーソルとクリック

### マウスカーソルの位置
マウスカーソルの位置は `Point` 型の値である。  
`Point` 型の値は X 座標の要素 `.x` と、Y 座標の要素 `.y` を持つ。  
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    while (System::Update())
    {
        Point pos = Cursor::Pos();

        emojiCat.drawAt(pos.x, 240);
    }
}
```

### Point 型
`Point` 型は `x, y`  の代わりに使える。
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    while (System::Update())
    {
        Point pos = Cursor::Pos();

        emojiCat.drawAt(pos);
    }
}
```

### Point 型の計算
`Point` は足し引きできる。
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    while (System::Update())
    {
        Point pos = Cursor::Pos();

        emojiCat.drawAt(pos + Point(100, 50));
    }
}
```

### if
マウスの左ボタンが押されているときに実行するプログラムは `if (MouseL.pressed())` に続く `{ }` の中に記述する。
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    while (System::Update())
    {
        if (MouseL.pressed())
        {
            emojiCat.drawAt(320, 240);
        }
    }
}
```

### else
`if (MouseL.pressed()){ }` に続く `else { }` には、条件を満たさないときに実行するプログラムを記述する。
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Texture emojiCat(Emoji(L"🐈"), TextureDesc::Mipped);

    while (System::Update())
    {
        if (MouseL.pressed())
        {
            emojiCat.drawAt(320, 240);
        }
        else
        {
            emojiCat.drawAt(340, 240);
        }
    }
}
```

# 宿題
絵文字の組み合わせで好きな映画のストーリーやワンシーンを表現する
- カーソル移動やクリックで場面が切り替わるなどのギミックも考えられる
- 理解している人は `for` などの構文を使ってもよい

# 次週予告
次週扱う内容
- 変数
- 円や長方形、曲線などを描く
- 画像を描く
- キーボード入力


