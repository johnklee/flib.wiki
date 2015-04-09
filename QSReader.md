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