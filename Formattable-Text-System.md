Formattable Text System(hereinafter called "FTS") is a function group to format the text in game such as NPC messages.

FTS includes 2 following elements.

## Formatting Command
You can use commands starts with $ (dollar sign) to format.

Generally commands has the following syntax.

Syntax: `$cmd=arg;`

We will show commands to below.

### Color
Syntax: `$c=#rrggbbaa;` `$c=#rrggbb;` `$c=#rgba;` `$c=#rgb;` `$c=color_code;`

You can specify a color-code of 8 or 4 digits of RGBA, a color-code of 6 or 3 digits of RGB or a HTML color name.

### Bold
Syntax: `$b;`

No parameters.

### Italic
Syntax: `$i;`

No parameters.

### Size
Syntax: `$sz=size;`

You can specify the size of text by integer value.

### Variable
Syntax: `$var=name;`

You can display the variable value. Also check [Variables of formatting command](Variables of formatting command).

### Reset
Syntax: `$r;`

Reset all format.

---

**The following commands are only supported by message window etc and ignored by other environments.**

### Wait
Syntax: `$w=time;`

Specify a waiting time by real numbers of unit of seconds.

### Prompt
Syntax: `$nod;`

Wait until users press the message feed key.

### Speed
Syntax: `$spd=time;`

Specify a speed multiplier by real numbers. The default is 1. Messages will be displayed in a moment if you specify 0 and values will be converted to the positive if you specify the negative.

----

We will show the example usage.

```
: "There is a dusty PC."
: "I turned on it."
: "$spd=0;A night in 1000 years. When 　$b;$c=yellow;seven rays　$!c; overlap in the sky, people will see $b;the dream of miracles$!b;."
: "$spd=0;Source: The Mystery of The Seven-color Meteor Shower"
```

## TextComponent

TextComponentは，C#から利用できる，FTSの実装です．

TextComponent クラスは，コンストラクターにて上記の装飾コマンドをコンパイルすることで，装飾済みの文字列データ，あるいは装飾された文字列の，文字単位の配列を取得するための API を提供します．

### TextComponent メソッド

#### string ToString();
Unityのリッチテキストに対応した形式でコンパイルされた文字列を返します．

```cs
var text = new TextComponent("千年に　一度の夜　$b;$c=yellow;七色の光　$r;空を重ねし時　人々は $b;キセキの夢$r;を 見るだろう");
Debug.Log(text.ToString());
```

#### static string Parse(string text);
指定したコマンド文字列をコンパイルし，Unityのリッチテキストに対応した形式で返します．

```cs
var uiText = GetComponent<Text>();
uiText.text = TextComponent.Parse("$c=orange;イ$c=yellow;ロ$c=purple;ド$c=#ff80ff;リ$c=green;ミ$c=#ff88c8;ド$c=red;リ");
```

### TextComponent プロパティ

#### TextElement[] Elements;
コンパイルされたテキストの要素配列を取得します．

```cs
uiText.text = "";
foreach (var te in tc.Elements)
{
    if (te.Nod)
        yield return new WaitUntil(UserTapped);
    if (te.Wait > 0)
        yield return new WaitForSecond(te.Speed);
    uiText.text += te.ToString();
    if (te.Speed > 0)
    yield return new WaitForSecond(speed * te.Speed);
}
```

### TextElement
FTS における，装飾情報などを含むテキストデータを持ちます．

型定義は以下の通りです．

```cs
public struct TextElement
{
    public string Text { get; set; }
    public float WaitTime { get; set; }
    public bool Bold { get; set; }
    public bool Italic { get; set; }
    public int Size { get; set; }
    public bool Nod { get; set; }
    public float Speed { get; set; }
    public string Color { get; set; }

    public override string ToString() { /*·_·*/ }
}
```

また，TextComponentをC#で安全かつ確実に構築するためのヘルパークラスがあります．

### TextComponentBuilder

TextComponentBuilderは，メソッドチェーンを用いてTextComponentを構築することができます．

#### メソッド

|メソッド|説明|
|---|---|
|TextComponentBuilder Text(string text);|プレーンテキストを設定します．|
|TextComponentBuilder Bold();|太字を設定します．|
|TextComponentBuilder Italic();|斜体を設定します．|
|TextComponentBuilder Color(UnityEngine.Color col);|色を設定します．|
|TextComponentBuilder Color(string col);|色を設定します．|
|TextComponentBuilder Size(int size);|サイズを設定します．|
|TextComponentBuilder Reset();|設定をリセットします．|
|TextComponentBuilder Wait(float time);|ウェイト値を設定します．|
|TextComponentBuilder Nod();|プロンプトを設定します．|
|TextComponentBuilder Speed(float time);|表示スピードを設定します．|
|TextComponentBuilder Variable(string name);|変数展開を設定します．|
|TextComponent Finish();|TextComponent に変換する．|

イメージ:

```cs
var text = new TextComponentBuilder()
           .Text("私の名前は")
           .Color(Color.red)
           .Bold()
           .Text("太郎")
           .Reset()
           .Text("です．")
           .Finish(); // TextComponent 型ができる
```