> 为防编码问题，同时照顾对相关内容了解较浅的外国友人（这对我们来说应该大概或许是深入到血液中的 &doge ），除注释外，代码使用了全英语。考虑到用例也会涉及到很多类名和实际概念重名，中文反而更难说清，因此用例以全英文给出（就是懒不想写第二份）。若有难懂之处可以联系添加中文用例。

All the codes could be found in the solution directory `UseCases`.

This package has two main uses.

One is to load the existed "annotation stores" so as to get the texts more easily. For example (project `UseCaseConsulting`):

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating.Zhouyi;

var s = """
{
    "n": "Test Store",
    "t": [
        "It is a test!"
    ],
    "g": [
        {
            "t": "Hexagram Index",
            "e": []
        },
        {
            "t": "Hexagram Name",
            "e": [
                {
                    "t": "111111",
                    "c": "Qian"
                }
            ]
        },
        {
            "t": "Hexagram Text",
            "e": [
                {
                    "t": "111111",
                    "c": "Text of Qian here"
                }
            ]
        },
        {
            "t": "Line Text",
            "e": [
                {
                    "t": "111111-0",
                    "c": "Line 1 of Qian"
                }
            ]
        }
    ]
}
""";

var store = ZhouyiStore.DeserializeFromJsonString(s);
Debug.Assert(store is not null);
// DeserializeFromJsonString will throw exceptions when failing.
// But 'store' might be null when 's' is just the string "null".

Console.WriteLine(store.Title);

var qian = store.GetHexagramByName("qian");
// case-insensitive by default
Debug.Assert(qian is not null);
// GetHexagramByName won't throw any exception but just return null.

Console.WriteLine($"{qian.Name}: {qian.Text}");
Console.WriteLine($"The first line: {qian.FirstLine.LineText}");
Console.WriteLine();

// Outputs:
// Test Store
// Qian: Text of Qian here
// The first line: Line 1 of Qian
```

So where does the "annotation stores" comes from? Now it is the second use (project `UseCaseCreating`):

```csharp
using YiJingFramework.Annotating.Zhouyi;
using YiJingFramework.Annotating.Zhouyi.Entities;
using YiJingFramework.PrimitiveTypes;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;

var store = new ZhouyiStore(null) {
    Title = "Test Store"
};
store.Tags.Add("It is a test!");

var qianPainting = new GuaHexagram(Enumerable.Repeat(Yinyang.Yang, 6));
var qian = new ZhouyiHexagram(qianPainting);
qian.Name = "Qian";
qian.Text = "Text of Qian here";
qian.FirstLine.LineText = "Line 1 of Qian";

store.UpdateStore(qian);

var s = store.SerializeToJsonString();
Console.WriteLine(s);
Console.WriteLine();

// Ouput: {"n":"Test Store","t":["It is a test!"],"g":[{"t":"Hexagram Index","e":[]},{"t":"Hexagram Name","e":[{"t":"111111","c":"Qian"}]},{"t":"Hexagram Text","e":[{"t":"111111","c":"Text of Qian here"}]},{"t":"Xiang (Hexagram)","e":[]},{"t":"Tuan","e":[]},{"t":"Wenyan","e":[]},{"t":"Line Text","e":[{"t":"111111-0","c":"Line 1 of Qian"}]},{"t":"Xiang (Line)","e":[]},{"t":"Hexagram Yong Text","e":[]},{"t":"Xiang (Yong)","e":[]}]}
```

Of course, we can also modify the existed annotation stores (project `UseCaseEditing`):

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating.Zhouyi;

static void PrintQian(string storeString)
{
    var store = ZhouyiStore.DeserializeFromJsonString(storeString);
    var qian = store?.GetHexagramByName("qian");
    Debug.Assert(qian is not null);

    Console.WriteLine($"{qian.Name}: {qian.Text}");
    Console.WriteLine($"The first line: {qian.FirstLine.LineText}");
    Console.WriteLine();
}

var s = """
{
    "n": "Test Store",
    "t": [
        "It is a test!"
    ],
    "g": [
        {
            "t": "Hexagram Index",
            "e": []
        },
        {
            "t": "Hexagram Name",
            "e": [
                {
                    "t": "111111",
                    "c": "Qian"
                }
            ]
        },
        {
            "t": "Hexagram Text",
            "e": [
                {
                    "t": "111111",
                    "c": "Text of Qian here"
                }
            ]
        },
        {
            "t": "Line Text",
            "e": [
                {
                    "t": "111111-0",
                    "c": "Line 1 of Qian"
                }
            ]
        }
    ]
}
""";

PrintQian(s);
// Outputs:
// Qian: Text of Qian here
// The first line: Line 1 of Qian

var store = ZhouyiStore.DeserializeFromJsonString(s);
Debug.Assert(store is not null);

var qian = store.GetHexagramByName("qian");
Debug.Assert(qian is not null);

qian.FirstLine.LineText = "QQQQQQQQQQQ";

store.UpdateStore(qian);

var newS = store.SerializeToJsonString();

PrintQian(newS);
// Outputs:
// Qian: Text of Qian here
// The first line: QQQQQQQQQQQ
```