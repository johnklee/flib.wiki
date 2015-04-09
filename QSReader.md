### Introduction
在 Java coding 中, 要打開檔案並一行行讀取內容的代碼常見如下: <br/>
```java
public static void NormalRead() throws Exception
{
    File f = new File("test.txt");
    BufferedReader br = new BufferedReader(new FileReader(f));
    String line;
    while((line=br.readLine())!=null)
    {
        System.out.printf("\t[Info] Read '%s'\n", line);
    }
    br.close();
}
```
假設有個測試檔案 "test.txt":
```
This ls line1
# This is note message
This is line3
This is line4
中文字

This is line4
```
由上面代碼讀入後, 輸出如下: <br/>
```
        [Info] Read 'This ls line1'
        [Info] Read '# This is note message'
        [Info] Read 'This is line3'
        [Info] Read 'This is line4'
        [Info] Read '����r'
        [Info] Read ''
        [Info] Read 'This is line4'
```
上面輸出有下面的問題: <br/>
* 因為檔案是 big5 編碼, 但是 Java 在讀出時使用 utf-8 編碼, 造成中文亂碼.
* 空白與註解行不希望列印出來.
* 代碼過於繁瑣

底下將透過類別 **QSReader** 來解決上面三個問題.

### 代碼過於繁瑣