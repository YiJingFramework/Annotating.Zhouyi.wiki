# 用例 Use Cases

此包有两种主要用法。

其一是读取现有的“注解仓库”，从而更方便地查找卦爻辞。

举例而言（ `UseCaseConsulting` 项目）：

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating.Zhouyi;

var s = """
{
  "n": "Test Store",
  "t": [
    "It is a test!"
  ],
  "gp": [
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
    }
  ],
  "gl": [
    {
      "t": "Line Text",
      "e": [
        {
          "t": "111111100000",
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

/* 
 * Outputs:
 * Test Store
 * Qian: Text of Qian here
 * The first line: Line 1 of Qian
 */
```

那么，“注解仓库”从哪来呢？这就是包的第二个用法（ `UseCaseCreating` 项目）：

```csharp
using System.Text.Json;
using YiJingFramework.Core;
using YiJingFramework.Annotating.Zhouyi;
using YiJingFramework.Annotating.Zhouyi.Entities;

var store = new ZhouyiStore(null) {
    Title = "Test Store"
};
store.Tags.Add("It is a test!");

var qianPainting = new Painting(Enumerable.Repeat(YinYang.Yang, 6));
var qian = new ZhouyiHexagram(qianPainting);
qian.Name = "Qian";
qian.Text = "Text of Qian here";
qian.FirstLine.LineText = "Line 1 of Qian";

store.UpdateStore(qian);

var s = store.SerializeToJsonString();
Console.WriteLine(s);
Console.WriteLine();

// Ouput: {"n":"Test Store","t":["It is a test!"],"gn":[],"gp":[{"t":"Hexagram Index","e":[]},{"t":"Hexagram Name","e":[{"t":"111111","c":"Qian"}]},{"t":"Hexagram Text","e":[{"t":"111111","c":"Text of Qian here"}]},{"t":"Xiang (Hexagram)","e":[]},{"t":"Tuan","e":[]},{"t":"Wenyan","e":[]},{"t":"Hexagram Yong Text","e":[]},{"t":"Xiang (Yong)","e":[]}],"gl":[{"t":"Line Text","e":[{"t":"111111100000","c":"Line 1 of Qian"}]},{"t":"Xiang (Line)","e":[]}]}
```

当然，也可以对现有的注解仓库进行修改（ `UseCaseEditing` 项目）：

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating.Zhouyi;

void PrintQian(string storeString)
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
  "gp": [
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
    }
  ],
  "gl": [
    {
      "t": "Line Text",
      "e": [
        {
          "t": "111111100000",
          "c": "Line 1 of Qian"
        }
      ]
    }
  ]
}
""";

PrintQian(s);
/* 
 * Outputs:
 * Qian: Text of Qian here
 * The first line: Line 1 of Qian
 */


var store = ZhouyiStore.DeserializeFromJsonString(s);
Debug.Assert(store is not null);

var qian = store.GetHexagramByName("qian");
Debug.Assert(qian is not null);

qian.FirstLine.LineText = "QQQQQQQQQQQ";

store.UpdateStore(qian);

var newS = store.SerializeToJsonString();

PrintQian(newS);
/* 
 * Outputs:
 * Qian: Text of Qian here
 * The first line: QQQQQQQQQQQ
 */
```

---

This package has two main uses.

One is to load the existed "annotation stores" so as to get the texts more easily. 

For example (project `UseCaseConsulting`):

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating.Zhouyi;

var s = """
{
  "n": "Test Store",
  "t": [
    "It is a test!"
  ],
  "gp": [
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
    }
  ],
  "gl": [
    {
      "t": "Line Text",
      "e": [
        {
          "t": "111111100000",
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

/* 
 * Outputs:
 * Test Store
 * Qian: Text of Qian here
 * The first line: Line 1 of Qian
 */
```

Now, where does the "annotation stores" comes from? And it is the second use (project `UseCaseCreating`):

```csharp
using System.Text.Json;
using YiJingFramework.Core;
using YiJingFramework.Annotating.Zhouyi;
using YiJingFramework.Annotating.Zhouyi.Entities;

var store = new ZhouyiStore(null) {
    Title = "Test Store"
};
store.Tags.Add("It is a test!");

var qianPainting = new Painting(Enumerable.Repeat(YinYang.Yang, 6));
var qian = new ZhouyiHexagram(qianPainting);
qian.Name = "Qian";
qian.Text = "Text of Qian here";
qian.FirstLine.LineText = "Line 1 of Qian";

store.UpdateStore(qian);

var s = store.SerializeToJsonString();
Console.WriteLine(s);
Console.WriteLine();

// Ouput: {"n":"Test Store","t":["It is a test!"],"gn":[],"gp":[{"t":"Hexagram Index","e":[]},{"t":"Hexagram Name","e":[{"t":"111111","c":"Qian"}]},{"t":"Hexagram Text","e":[{"t":"111111","c":"Text of Qian here"}]},{"t":"Xiang (Hexagram)","e":[]},{"t":"Tuan","e":[]},{"t":"Wenyan","e":[]},{"t":"Hexagram Yong Text","e":[]},{"t":"Xiang (Yong)","e":[]}],"gl":[{"t":"Line Text","e":[{"t":"111111100000","c":"Line 1 of Qian"}]},{"t":"Xiang (Line)","e":[]}]}
```

Of course, we can modify the existed annotation stores (project `UseCaseEditing`):

```csharp
using System.Diagnostics;
using YiJingFramework.Annotating.Zhouyi;

void PrintQian(string storeString)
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
  "gp": [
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
    }
  ],
  "gl": [
    {
      "t": "Line Text",
      "e": [
        {
          "t": "111111100000",
          "c": "Line 1 of Qian"
        }
      ]
    }
  ]
}
""";

PrintQian(s);
/* 
 * Outputs:
 * Qian: Text of Qian here
 * The first line: Line 1 of Qian
 */


var store = ZhouyiStore.DeserializeFromJsonString(s);
Debug.Assert(store is not null);

var qian = store.GetHexagramByName("qian");
Debug.Assert(qian is not null);

qian.FirstLine.LineText = "QQQQQQQQQQQ";

store.UpdateStore(qian);

var newS = store.SerializeToJsonString();

PrintQian(newS);
/* 
 * Outputs:
 * Qian: Text of Qian here
 * The first line: QQQQQQQQQQQ
 */
```