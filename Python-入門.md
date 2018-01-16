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

`C:\Users\rakuf\Desktop\wk>python`

`Python 3.6.4 (v3.6.4:d48eceb, Dec 19 2017, 06:04:45) [MSC v.1900 32 bit (Intel)] on win32`

`Type "help", "copyright", "credits" or "license" for more information.`
***
# hellow world(対話モード)
`>>> print("hellow world!!!")`
 
`hellow world!!!`

## 対話モードの終了
`>>> quit()`

`C:\Users\rakuf\Desktop\wk>`
***
# インデント
※注意：ブロックごとにインデントしないと認識ができない。
***
# 変数
 ## code
`# -*- coding: utf-8 -*-`

`# 変数を定義する`

`a = 1 # 数値`

`b = 'ABC' # 文字列`

`c = [1, 2, 3, 4, 5] # リスト`

`d = {'apple': 10, 'orange': 20, 'banana': 30}  # 辞書`
 
`# 定義した変数の内容を出力してみる`

`print(a) `

`print(b)`

`print(c) `

`print(d)`
 ## 結果
`C:\Users\rakuf\Desktop\wk>python test.py`

`1`

`ABC`

`[1, 2, 3, 4, 5]`

`{'apple': 10, 'orange': 20, 'banana': 30}`