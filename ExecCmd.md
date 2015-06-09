### Introduction
如果你需要 Java 執行外部的程式, 通常會使用到 **[Runtime](http://docs.oracle.com/javase/7/docs/api/java/lang/Runtime.html)** 類別. 一個使用範例代碼如下:<br/>
```groovy
#!/usr/bin/env groovy
import java.io.BufferedReader;
import java.io.InputStreamReader;

Runtime runtime = Runtime.getRuntime();
try
{
    Process process = runtime.exec("dir");
    BufferedReader sb = new BufferedReader(new InputStreamReader(process.getInputStream()));
    String line;
    while ((line = sb.readLine()) != null)
    {
        System.out.printf("%s\n", line);
    }
    System.out.printf("Return code=%d\n", process.waitFor());
}
catch (Exception e)
{                                                                                                                                               e.printStackTrace()
}
```