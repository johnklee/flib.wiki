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