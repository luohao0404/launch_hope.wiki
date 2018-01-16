***
# Pythonとは
　　軽量なスクリプト型プログラミング言語
***
# 特徴
　　軽量、対話型
***
# Download
　　公式：http://www.python.org
***
# インストール
* 　　windows環境変数の設定（自動設定選択可能）
* 　　確認：cmdでpython

```
C:\Users\rakuf\Desktop\wk>python
Python 3.6.4 (v3.6.4:d48eceb, Dec 19 2017, 06:04:45) [MSC v.1900 32 bit (Intel)] on win32
Type "help", "copyright", "credits" or "license" for more information.
```
***
# hellow world(対話モード)

```
>>> print("hellow world!!!")
hellow world!!!
```

## 対話モードの終了
```
>>> quit()
C:\Users\rakuf\Desktop\wk>
```
***
# インデント
※注意：ブロックごとにインデントしないと認識ができない。
***
# 変数

```python3:test.py
# -*- coding: utf-8 -*-
# 定義
a = 1 # 数値
b = 'ABC' # 文字列
c = [1, 2, 3, 4, 5] # リスト
d = {'apple': 10, 'orange': 20, 'banana': 30}  # 辞書
# 出力
print(a) 
print(b)
print(c) 
print(d)
```

結果

```
1
ABC
[1, 2, 3, 4, 5]
{'apple': 10, 'orange': 20, 'banana': 30}
```

## 数値

```python3:test.py
# -*- coding: utf-8 -*-

# 定義
a = 1 # int
b = 2.0 # float
c = 3 + 4j # complex
d = complex(5,6) # complex
 
# 出力
print(a) 
print(b)
print(c.real) 
print(d.imag)
```

結果

```
1
2.0
3.0
6.0
```


