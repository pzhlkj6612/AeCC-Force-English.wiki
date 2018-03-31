# Tricks I Used

## String Table Loader

#### Introduction

Before this, I was looking for a easy way to generate contents in *Resource files*(```<AppName>.rc``` and ```Resource.h```) instead of using Visual Studio's integrated editor, so I had written [a simple tool](https://github.com/pzhlkj6612/MFC-StringTable-Generator-1) to do that.
But unfortunately, the IDs of every dialog, control and string are Macro Definitions at all.
In other words, I can't find anything what I need by the regularity of IDs' name when the MFC program is running.

Afterwards, I got some progress about that.
ID's name is used to read and the covered Index(unsigned integer) is used to refer and make itself unique.
So I tried sorting all dialogs and controls by their index, and added a same big number to them, as the index of strings which belong to those objects.
Now, I can use the program to get each dialog and control's corresponding string ID, directly and easily.

<br/>

#### Details

##### Naming rules

Type|Abbr.
:-|:-:
Dialog|DLG
Static Text|STC
Edit Control|EDT
Syslink|LNK
Button|BTN
Picture Control|PIC
Group Box|GRP

##### Key

Index|Range|Be used to
:-|:-|-
1|-|*IDR_MAINFRAME*
2-9|-|*Reserved*
10-99|10-99|**Dialogs**
100-999|-|*Reserved*
1000-9999|00-99|**Controls** in each dialog
10000-30009|-|*Reserved*
30010-30099|00-89|**Static caption** for dialogs' caption
30100-30999|-|*Reserved*
31000-39999|00-99|**Static caption** for controls in each dialog
40000-40199|-|*Reserved*
40200-40299|00-99|Other **strings**
40300-49999|-|*Reserved*
50000-50099|00-99|**Bitmaps...?**
50100-65535|-|*Reserved*

##### Example

After consideration, I think 30000 can be the suitable difference:

Control or Dialog ID|Index|String ID of Control or Dialog ID|Index (added 30000)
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

#### Code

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
View full code at [AeCC-Force-English/StringsLoader.cpp at master ¡¤ pzhlkj6612/AeCC-Force-English](https://github.com/pzhlkj6612/AeCC-Force-English/blob/master/AeCC-Force-English/StringsLoader.cpp)
