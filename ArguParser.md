###Introduction
常常在寫Code 的人一定會面對到的問題, 就是如何從 Console 讀入使用者下的參數即Argument. 因為寫久了有點悶, 不想再面對成山成海的 if/else 迴圈, 所以就寫了這個 ArguParser 類別並放入 Flib 這個 library 裡面, 主要就是解決開發人員需要頻繁的讀取 Console 參數所面臨的問題. 而這個類別有一部分是參考 Python 中的 [std library argparse](http://docs.python.org/dev/library/argparse.html) <br/>
<br/>
###功能介紹
首先我些來介紹它的使用方法, 首先我們會用到 java.util.HashMap 來存放我們對 Console 參數的定義, 其中Key 是存放參數的標示如 '-a,--auto' 等, 如果有多個標示, 可以用',' 分隔開來. 再來是Value存放該參數的定義, 稍後透過 Argument 的介面可以將你設定過的參數說明取出來. 最後再將實際由 Main 函數讀入的 String args 與你定義的參數傳入類別 ArguParser. 接下來就參考下面的使用範例.<br/>
<br/>
###使用說明