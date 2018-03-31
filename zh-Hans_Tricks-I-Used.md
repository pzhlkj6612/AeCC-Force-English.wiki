# 我使用的一些技巧

## 字符串表加载器

#### 介绍

此前，我一直在寻找一种简单的方法去生成资源文件(```<应用名称>.rc``` 和 ```Resource.h```)中的内容，所以写过一个简单的[小工具](https://github.com/pzhlkj6612/MFC-StringTable-Generator-1)。
但不幸的是，所有的 ID 都是宏定义。
换言之，在 MFC 程序运行时我不能通过任何关于 ID 名称的规律去找到我需要的东西。

后来，我取得了一些进展。
ID 的名称仅仅是用来读的，但 ID 所盖住的索引值（无符号整数）却能被用来做引用和区分。
所以我将控件和对话框按照索引值排序，并给它们加上了一个相同的大数，作为属于那些对象的字符串的索引值。
现在，我已能够直接且简单地使用程序得到对话框、控件们对应的字符串了。

<br/>

#### 细节

##### 命名规则

类型|缩写
:-|:-:
Dialog|DLG
Static Text|STC
Edit Control|EDT
Syslink|LNK
Button|BTN
Picture Control|PIC
Group Box|GRP

##### 关键

索引值|范围|用途
:-|:-|-
1|-|*IDR_MAINFRAME*
2-9|-|*保留*
10-99|10-99|**对话框**
100-999|-|*保留*
1000-9999|00-99|每个对话框里的**控件**
10000-30009|-|*保留*
30010-30099|00-89|每个对话框的**静态标题**
30100-30999|-|*保留*
31000-39999|00-99|每个对话框里的控件的**静态标题**
40000-40199|-|*保留*
40200-40299|00-99|其它**字符串**
40300-49999|-|*保留*
50000-50099|00-99|**图片啥的**
50100-65535|-|*保留*

##### 例子

经过考虑，我认为 30000 是一个合适的差值：

控件与对话框的 ID|索引值|控件与对话框的对应字符串的 ID|索引值（加上了 30000）
-|-|-|-
DLG_10|10|IDS_DLG_10|30010
DLG_10_BTN_00|1000|IDS_DLG_10_BTN_00|31000
DLG_10_STC_01|1001|IDS_DLG_10_STC_01|31001
DLG_11|11|IDS_DLG_11|30011
DLG_11_EDT_03|1103|IDS_DLG_11_EDT_03|31103
DLG_11_LNK_04|1104|IDS_DLG_11_LNK_04|31104
...|...|...|...
DLG_99|99|IDS_DLG_99|30099
DLG_99_STC_01|9901|IDS_DLG_99_STC_01|39901
DLG_99_BTN_44|9944|IDS_DLG_99_BTN_44|39944
DLG_99_EDT_99|9999|IDS_DLG_99_EDT_99|39999

<br/>

#### 代码

```CPP
void CSLoader::SetAllText(int dialogID) {
	m_buffer = GetString(30000 + dialogID);
	SetWindowText(m_hWnd, m_buffer);

	for (int i = 0; i < 100; i++) {
		if (!m_buffer.LoadString(30000 + 100 * dialogID + i)) { continue; }
		SetDlgItemText(m_hWnd, 100 * dialogID + i, m_buffer);
	}
}
```
去这里查看所有的代码：[AeCC-Force-English/StringsLoader.cpp at master · pzhlkj6612/AeCC-Force-English](https://github.com/pzhlkj6612/AeCC-Force-English/blob/master/AeCC-Force-English/StringsLoader.cpp)
