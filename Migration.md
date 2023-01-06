# 迁移 Migration

如果正在使用 `YiJingFramework.References.Zhouyi` 或者 `YiJingFramework.References.Zhouyi.Zhuan` ，建议迁移到 `YiJingFramework.Annotating.Zhouyi` ，因为前者已经停止更新。

他们的功能不完全一致，比如 `YiJingFramework.Annotating.Zhouyi` 可能缺失八卦的五行和先天数，但这基本不会造成障碍。

关于从旧的 Translation 到新的注解仓库的迁移，可以使用以下代码（项目 `ConverterFromReferencesTranslations` ）：

```csharp
using System.Text.Encodings.Web;
using YiJingFramework.Core;
using YiJingFramework.References.Zhouyi.Zhuan;
using A = YiJingFramework.Annotating.Zhouyi;
using R = YiJingFramework.References.Zhouyi;

Console.WriteLine("Please enter the path of the old translation file (jing):");
var jingPath = Console.ReadLine();

Console.WriteLine("Please enter the path of the old translation file (xiang):");
var xiangPath = Console.ReadLine();

Console.WriteLine("Please enter the path of the old translation file (tuan):");
var tuanPath = Console.ReadLine();

var store = new A.ZhouyiStore(null);
if (!string.IsNullOrEmpty(jingPath))
{
    var zhouyi = new R.Zhouyi(jingPath);
    for (int i = 0; i < 8; i++)
    {
        var painting = Painting.Parse(Convert.ToString(i, 2).PadLeft(3, '0'));
        var trigram = zhouyi.GetTrigram(painting);
        var newTrigram = store.GetTrigram(trigram.GetPainting());

        newTrigram.Nature = trigram.Nature;
        newTrigram.Name = trigram.Name;

        store.UpdateStore(newTrigram);
    }
    for (int i = 1; i <= 64; i++)
    {
        var hexagram = zhouyi.GetHexagram(i);
        var newHexagram = store.GetHexagram(hexagram.GetPainting());

        newHexagram.Index = hexagram.Index.ToString();
        newHexagram.Name = hexagram.Name;
        newHexagram.Text = hexagram.Text;

        newHexagram.FirstLine.LineText = hexagram.FirstLine.LineText;
        newHexagram.SecondLine.LineText = hexagram.SecondLine.LineText;
        newHexagram.ThirdLine.LineText = hexagram.ThirdLine.LineText;
        newHexagram.FourthLine.LineText = hexagram.FourthLine.LineText;
        newHexagram.FifthLine.LineText = hexagram.FifthLine.LineText;
        newHexagram.SixthLine.LineText = hexagram.SixthLine.LineText;
        newHexagram.Yong.LineText = hexagram.ApplyNinesOrApplySixes?.LineText;

        store.UpdateStore(newHexagram);
    }
}

if (!string.IsNullOrEmpty(xiangPath))
{
    var zhouyi = new R.Zhouyi();
    var xiang = new XiangZhuan(xiangPath);
    for (int i = 1; i <= 64; i++)
    {
        var hexagram = zhouyi.GetHexagram(i);
        var newHexagram = store.GetHexagram(hexagram.GetPainting());

        newHexagram.Xiang = xiang[hexagram];

        newHexagram.FirstLine.Xiang = xiang[hexagram.FirstLine];
        newHexagram.SecondLine.Xiang = xiang[hexagram.SecondLine];
        newHexagram.ThirdLine.Xiang = xiang[hexagram.ThirdLine];
        newHexagram.FourthLine.Xiang = xiang[hexagram.FourthLine];
        newHexagram.FifthLine.Xiang = xiang[hexagram.FifthLine];
        newHexagram.SixthLine.Xiang = xiang[hexagram.SixthLine];
        if (hexagram.ApplyNinesOrApplySixes is not null)
            newHexagram.Yong.Xiang = xiang[hexagram.ApplyNinesOrApplySixes];

        store.UpdateStore(newHexagram);
    }
}

if (!string.IsNullOrEmpty(tuanPath))
{
    var zhouyi = new R.Zhouyi();
    var tuan = new Tuanzhuan(tuanPath);
    for (int i = 1; i <= 64; i++)
    {
        var hexagram = zhouyi.GetHexagram(i);
        var newHexagram = store.GetHexagram(hexagram.GetPainting());

        newHexagram.Tuan = tuan[hexagram];

        store.UpdateStore(newHexagram);
    }
}

Console.WriteLine(store.SerializeToJsonString(new() {
    WriteIndented = true,
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping
}));

Console.WriteLine("Please enter the path of the new store file:");
var newPath = Console.ReadLine();
if (!string.IsNullOrEmpty(newPath))
    File.WriteAllText(newPath, store.SerializeToJsonString());
```

我们也会在 [v1.0.0 版本的 Release](https://github.com/YiJingFramework/YiJingFramework.Annotating.Zhouyi/releases/tag/v1.0.0) 中将上述代码所生成的程序给出，需要使用 dotnet 7 或更高版本的运行时运行。

---

If you are using `YiJingFramework.References.Zhouyi` or `YiJingFramework.References.Zhouyi.Zhuan`, it is recommended to migrate to `YiJingFramework.Annotating.Zhouyi` since the former ones will no longer update.

Their functions are not completely the same. For example `YiJingFramework.Annotating.Zhouyi` does not contains the features about the trigrams' five element and index, but this won't affect much.

About the migration from the old Translation to the new annotation store, you can use the following codes (project `ConverterFromReferencesTranslations`):

```csharp
using System.Text.Encodings.Web;
using YiJingFramework.Core;
using YiJingFramework.References.Zhouyi.Zhuan;
using A = YiJingFramework.Annotating.Zhouyi;
using R = YiJingFramework.References.Zhouyi;

Console.WriteLine("Please enter the path of the old translation file (jing):");
var jingPath = Console.ReadLine();

Console.WriteLine("Please enter the path of the old translation file (xiang):");
var xiangPath = Console.ReadLine();

Console.WriteLine("Please enter the path of the old translation file (tuan):");
var tuanPath = Console.ReadLine();

var store = new A.ZhouyiStore(null);
if (!string.IsNullOrEmpty(jingPath))
{
    var zhouyi = new R.Zhouyi(jingPath);
    for (int i = 0; i < 8; i++)
    {
        var painting = Painting.Parse(Convert.ToString(i, 2).PadLeft(3, '0'));
        var trigram = zhouyi.GetTrigram(painting);
        var newTrigram = store.GetTrigram(trigram.GetPainting());

        newTrigram.Nature = trigram.Nature;
        newTrigram.Name = trigram.Name;

        store.UpdateStore(newTrigram);
    }
    for (int i = 1; i <= 64; i++)
    {
        var hexagram = zhouyi.GetHexagram(i);
        var newHexagram = store.GetHexagram(hexagram.GetPainting());

        newHexagram.Index = hexagram.Index.ToString();
        newHexagram.Name = hexagram.Name;
        newHexagram.Text = hexagram.Text;

        newHexagram.FirstLine.LineText = hexagram.FirstLine.LineText;
        newHexagram.SecondLine.LineText = hexagram.SecondLine.LineText;
        newHexagram.ThirdLine.LineText = hexagram.ThirdLine.LineText;
        newHexagram.FourthLine.LineText = hexagram.FourthLine.LineText;
        newHexagram.FifthLine.LineText = hexagram.FifthLine.LineText;
        newHexagram.SixthLine.LineText = hexagram.SixthLine.LineText;
        newHexagram.Yong.LineText = hexagram.ApplyNinesOrApplySixes?.LineText;

        store.UpdateStore(newHexagram);
    }
}

if (!string.IsNullOrEmpty(xiangPath))
{
    var zhouyi = new R.Zhouyi();
    var xiang = new XiangZhuan(xiangPath);
    for (int i = 1; i <= 64; i++)
    {
        var hexagram = zhouyi.GetHexagram(i);
        var newHexagram = store.GetHexagram(hexagram.GetPainting());

        newHexagram.Xiang = xiang[hexagram];

        newHexagram.FirstLine.Xiang = xiang[hexagram.FirstLine];
        newHexagram.SecondLine.Xiang = xiang[hexagram.SecondLine];
        newHexagram.ThirdLine.Xiang = xiang[hexagram.ThirdLine];
        newHexagram.FourthLine.Xiang = xiang[hexagram.FourthLine];
        newHexagram.FifthLine.Xiang = xiang[hexagram.FifthLine];
        newHexagram.SixthLine.Xiang = xiang[hexagram.SixthLine];
        if (hexagram.ApplyNinesOrApplySixes is not null)
            newHexagram.Yong.Xiang = xiang[hexagram.ApplyNinesOrApplySixes];

        store.UpdateStore(newHexagram);
    }
}

if (!string.IsNullOrEmpty(tuanPath))
{
    var zhouyi = new R.Zhouyi();
    var tuan = new Tuanzhuan(tuanPath);
    for (int i = 1; i <= 64; i++)
    {
        var hexagram = zhouyi.GetHexagram(i);
        var newHexagram = store.GetHexagram(hexagram.GetPainting());

        newHexagram.Tuan = tuan[hexagram];

        store.UpdateStore(newHexagram);
    }
}

Console.WriteLine(store.SerializeToJsonString(new() {
    WriteIndented = true,
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping
}));

Console.WriteLine("Please enter the path of the new store file:");
var newPath = Console.ReadLine();
if (!string.IsNullOrEmpty(newPath))
    File.WriteAllText(newPath, store.SerializeToJsonString());
```

We will also put the program generated with the above code in the [Release of v1.0.0](https://github.com/YiJingFramework/YiJingFramework.Annotating.Zhouyi/releases/tag/v1.0.0). You can run it with dotnet runtime 7 or higher.