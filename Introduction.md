# 简介

此包提供了一套针对《周易》与《易传》的注解仓库读写方案。举例而言：

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating.Zhouyi;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

var storeUri = "https://yueyinqiu.github.io/my-yijing-annotation-stores/975345ca/2023-08-02-1.json";
var httpClient = new HttpClient();
var storeString = await httpClient.GetStringAsync(storeUri);
var store = ZhouyiStore.DeserializeFromJsonString(storeString);
Debug.Assert(store is not null);

var qian = store.GetHexagram(GuaHexagram.Parse("111111"));
Console.WriteLine(qian.Yong.LineText); // 见群龙无首吉
```

上例中，是下载了一个注解仓库，当然也可以直接读取本地文件。然后可以 `GetHexagram` 获取到 `ZhouyiHexagram` ，其中包括各种卦辞爻辞。

`ZhouyiStore` 的内部维护了一个 `AnnotationStore` （在 [YiJingFramework.Annotating](https://github.com/YiJingFramework/Annotating/wiki) 中），可以通过它的 `Store` 属性取得内部的仓库。所有和文件相关的操作都是由内部的仓库完成的，而 `ZhouyiStore` 只是访问这个内部仓库来产生 `ZhouyiHexagram` 、 `ZhouyiTrigram` 、 `Xici` 、 `Shuogua` 、 `Xugua` 、 `Zagua` 等对象。 `ZhouyiStore` 可能访问的注解组也提供在了 `Groups` 属性中。不过，除非有特殊要求，一般不建议直接访问内部仓库，而是应该使用 `ZhouyiStore.UpdateStore` 方法。

其中，获取到的 `ZhouyiHexagram` 等对象与仓库没有绑定关系。也就是说，对它们的修改不会同步到仓库中，同时仓库的修改不会导致已获取到的对象发生变化。如果要根据生成的对象来修改仓库，可以使用前面提到的 `UpdateStore` 方法，如：

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating;
using YiJingFramework.Annotating.Zhouyi;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

var innerStore = new AnnotationStore();
var store = new ZhouyiStore(innerStore);

innerStore.Title = "Store Title";
Console.WriteLine(store.Title); // Store Title
store.Title = "Title Store";
Console.WriteLine(innerStore.Title); // Title Store

store.Groups.HexagramNameGroup.AddEntry("111111", "Qian");

var qian1 = store.GetHexagramByName("qian");
Debug.Assert(qian1 is not null);
Console.WriteLine(qian1.Name); // qian

qian1.Name = "QIAN";
var qian2 = store.GetHexagram(GuaHexagram.Parse("111111"));
Console.WriteLine(qian2.Name); // qian
store.UpdateStore(qian1);
Console.WriteLine(qian2.Name); // qian

var qian3 = store.GetHexagram(GuaHexagram.Parse("111111"));
Console.WriteLine(qian3.Name); // QIAN
```

没有绑定关系也造成了一些限制，比如我们没法直接将 `ZhouyiHexagram` 拆为两个 `ZhouyiTrigram` ，因为不知道应该由谁来提供注解，因此需要额外传递一个 `ZhouyiStore` ，如：

```csharp
using System.Diagnostics;
using System.Net.Http.Json;
using YiJingFramework.Annotating.Zhouyi;
using YiJingFramework.Annotating.Zhouyi.Entities;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

var storeUri = "https://yueyinqiu.github.io/my-yijing-annotation-stores/975345ca/2023-08-02-1.json";
var httpClient = new HttpClient();
var store = await httpClient.GetFromJsonAsync<ZhouyiStore>(storeUri);
Debug.Assert(store is not null);

var qian = store.GetHexagram(GuaHexagram.Parse("111111"));
(GuaTrigram upper, _) = qian.SplitToTrigrams();
(_, ZhouyiTrigram lower) = qian.SplitToTrigrams(store);
Console.WriteLine(upper[0]); // Yang
Console.WriteLine(lower.Name); // 乾
```

通常，自己制作一个注解仓库是非常复杂的，正常情况下，我们会使用他人制作好的注解仓库。可以在[这里](./Known-Annotation-Stores)找到一些优秀的注解仓库。这些仓库中，通常会包含系辞等内容，但是我们的最终应用里有时候只需要卦爻辞，所以这里给一个清除不需要的注解的方案，从而展示一下相关的功能：

```csharp
using System.Diagnostics;
using System.Net.Http.Json;
using System.Text.Json;
using YiJingFramework.Annotating.Zhouyi;
using YiJingFramework.Annotating.Zhouyi.Entities;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

var storeUri = "https://yueyinqiu.github.io/my-yijing-annotation-stores/975345ca/2023-08-02-1.json";
var httpClient = new HttpClient();
var store = await httpClient.GetFromJsonAsync<ZhouyiStore>(storeUri);
Debug.Assert(store is not null);

store.Title = $"{store.Title} For MyApplication";

store.Tags.Clear();
store.Tags.Add(
    $"此注解仓库专门为 MyApplication 进行过调整，可能缺少部分信息。" +
    $"原仓库：{storeUri}");

for(int i = 0; i < 64; i++)
{
    var gua = GuaHexagram.Parse(Convert.ToString(i, 2).PadLeft(6, '0'));
    var hexagram = store.GetHexagram(gua);
    hexagram.Xiang = null;
    hexagram.Tuan = null;
    hexagram.Wenyan = null;
    foreach(var line in hexagram.EnumerateLines())
    {
        line.Xiang = null;
    }
    store.UpdateStore(hexagram);
}

store.UpdateStore(new Shuogua());
store.UpdateStore(new Xugua());
store.UpdateStore(new Zagua());
store.UpdateStore(new Xici());

using var outputStream = new FileStream("./zhouyi-for-MyApplication.json", FileMode.Create);
await JsonSerializer.SerializeAsync(outputStream, store);
```

> 当然，它不会主动删除 `AnnotationGroup` ，所以修改内部仓库可以让它体积更小。但是不建议这样做。

再来一个到处《周易》全文的示例作为收尾吧：

```csharp
using System.Diagnostics;
using System.Net.Http.Json;
using YiJingFramework.Annotating.Zhouyi;

var uri = "https://yueyinqiu.github.io/my-yijing-annotation-stores/975345ca/2023-08-02-1.json";
var httpClient = new HttpClient();
var zhouyi = await httpClient.GetFromJsonAsync<ZhouyiStore>(uri);
Debug.Assert(zhouyi is not null);

using StreamWriter output = new StreamWriter("./output.md");

void WriteGua(int index)
{
    Debug.Assert(zhouyi is not null);
    var gua = zhouyi.GetHexagramByIndex(index.ToString("00"));
    Debug.Assert(gua is not null);
    var (upperPainting, lowerPainting) = gua.SplitToTrigrams();
    var upper = zhouyi.GetTrigram(upperPainting);
    var lower = zhouyi.GetTrigram(lowerPainting);

    var titlePart1 = $"第 {gua.Index} 卦";
    var titlePart2 = gua.Name;
    var titlePart3 = upperPainting == lowerPainting ?
        $"{gua.Name}为{upper.Nature}" :
        $"{upper.Nature}{lower.Nature}{gua.Name}";
    string titlePart4 = $"{upper.Name}上{lower.Name}下";

    output.WriteLine($"## {titlePart1} {titlePart2} {titlePart3} {titlePart4}");
    output.WriteLine();

    output.WriteLine($"{gua.Name}：{gua.Text}");
    output.WriteLine();

    output.WriteLine($"象曰：{gua.Xiang}");
    output.WriteLine();

    output.WriteLine($"彖曰：{gua.Tuan}");
    output.WriteLine();

    foreach (var line in gua.EnumerateLines(true))
    {
        if (line.LineText is null)
            continue;

        var yinyang = line.YinYang ?? gua.FirstLine.YinYang;
        Debug.Assert(yinyang.HasValue);
        var yinyangString = yinyang.Value.IsYang ? "九" : "六";
        output.WriteLine(line.LineIndex switch
        {
            1 => $"初{yinyangString}：{line.LineText}",
            2 => $"{yinyangString}二：{line.LineText}",
            3 => $"{yinyangString}三：{line.LineText}",
            4 => $"{yinyangString}四：{line.LineText}",
            5 => $"{yinyangString}五：{line.LineText}",
            6 => $"上{yinyangString}：{line.LineText}",
            _ => $"用{yinyangString}：{line.LineText}",
        });
        output.WriteLine();

        output.WriteLine($"象曰：{line.Xiang}");
        output.WriteLine();
    }

    if (gua.Wenyan is not null)
    {
        output.WriteLine($"文言：{gua.Wenyan}");
        output.WriteLine();
    }
}

output.WriteLine("# 经、象、彖 上");
output.WriteLine();

for (int i = 1; i <= 30; i++)
{
    WriteGua(i);
}

output.WriteLine("# 经、象、彖 下");
output.WriteLine();

for (int i = 31; i <= 64; i++)
{
    WriteGua(i);
}

output.WriteLine("# 易传其他");
output.WriteLine();

output.WriteLine("## 系辞 上");
output.WriteLine();

var markdownNewLine = $"{Environment.NewLine}{Environment.NewLine}";
output.WriteLine(zhouyi.GetXici().PartA?.ReplaceLineEndings(markdownNewLine));
output.WriteLine();

output.WriteLine("## 系辞 下");
output.WriteLine();

output.WriteLine(zhouyi.GetXici().PartB?.ReplaceLineEndings(markdownNewLine));
output.WriteLine();

output.WriteLine("## 说卦");
output.WriteLine();

output.WriteLine(zhouyi.GetShuogua().Content?.ReplaceLineEndings(markdownNewLine));
output.WriteLine();

output.WriteLine("## 序卦");
output.WriteLine();

output.WriteLine(zhouyi.GetXugua().Content?.ReplaceLineEndings(markdownNewLine));
output.WriteLine();

output.WriteLine("## 杂卦");
output.WriteLine();

output.WriteLine(zhouyi.GetZagua().Content?.ReplaceLineEndings(markdownNewLine));
output.WriteLine();
```

> 这个示例中，要求所用的仓库是以 `"00"` 格式的数字作为 `ZhouyiHexagram.Index` 的。这不是对所有仓库通用的。如果您是在自己制作注解仓库，也不需要把这个作为要求，使用中文也完全没问题。这也是为什么我们选择 `string` 作为 `Index` 的类型。
