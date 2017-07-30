# 3.1 テキストを表示する

```cpp
# include <Siv3D.hpp>

void Main()
{
    // 大きさ 30 のフォントを用意
    const Font font(30);

    while (System::Update())
    {
        // テキストを表示する
        font(L"ようこそ、Siv3D の世界へ！").draw();
    }
}
```

## （注意）正しくないコード

`Font` をメインループで毎回作成するのは好ましくありません。

```cpp
// 間違ったプログラム
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        // NG!
        // フォントを毎フレーム作成・破棄するため動作が遅い
        Font(30)(L"ようこそ、Siv3D の世界へ！").draw();
    }
}
```

# 3.2 テキストの位置を指定する

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Font font(30);

    while (System::Update())
    {
        font(L"ようこそ、Siv3D の世界へ！").draw(200, 100);
    }
}
```

# 3.3 テキストに色を付ける

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Font font(30);

    while (System::Update())
    {
        font(L"ようこそ、Siv3D の世界へ！").draw(200, 100, ColorF(0.3, 0.7, 1.0));
    }
}
```


# 3.4 改行する
テキストに `'\n'` があると改行します。

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Font font(30);

    while (System::Update())
    {
        font(L"古池や\n蛙飛びこむ\n水の音").draw(200, 100, ColorF(0.3, 0.7, 1.0));
    }
}
```


# 3.5 フォントのサイズ

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Font font1(20);

    const Font font2(40);

    const Font font3(60);

    const String text = L"ようこそ、Siv3D の世界へ！";

    while (System::Update())
    {
        font1(text).draw();

        font2(text).draw(0, 100);

        font3(text).draw(0, 200);
    }
}
```


# 3.6 フォントの種類

```cpp
# include <Siv3D.hpp>

void Main()
{
    // デフォルトのフォント（普通）
    const Font fontDefault(35);

    // とても細い
    const Font fontThin(35, Typeface::Thin);

    // 細い
    const Font fontLight(35, Typeface::Light);

    // 普通
    const Font fontRegular(35, Typeface::Regular);

    // やや太い
    const Font fontMedium(35, Typeface::Medium);

    // 太い
    const Font fontBold(35, Typeface::Bold);

    // とても太い
    const Font fontHeavy(35, Typeface::Heavy);

    // 非常に太い
    const Font fontBlack(35, Typeface::Black);

    const String text = L"ABC abc 123 あいう";

    while (System::Update())
    {
        fontDefault(text).draw();

        fontThin(text).draw(0, 60);

        fontLight(text).draw(0, 120);

        fontRegular(text).draw(0, 180);

        fontMedium(text).draw(0, 240);

        fontBold(text).draw(0, 300);

        fontHeavy(text).draw(0, 360);

        fontBlack(text).draw(0, 420);
    }
}
```


# 3.7 テキストが表示される領域

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Font font(50);

    while (System::Update())
    {
        // テキストが表示される領域を計算
        const RectF rect = font(L"ABC abc 123").region(50, 100);

        // 四角形を描画
        rect.draw(Palette::Green);

        // フォントを描画
        font(L"ABC abc 123").draw(50, 100);
    }
}
```

# 3.8 テキストファイルから読み込む

```cpp
# include <Siv3D.hpp>

void Main()
{
    TextReader reader(L"Example/test.txt");

    String line;

    while (reader.readLine(line))
    {
        Print << line;
    }

    while (System::Update())
    {

    }
}
```
