### Introduction
常常我們需要將 byte 使用 hex string 列印出來, 檢視 binary 內容. 這時你便可以使用到這個類別上 static 的函數. <br/>
### Usage
接著簡單介紹 **HexByteKit** 提供靜態方法的使用. 底下我們先定義一個測試使用的字串: <br/>
```java
String str = "abcABC123繁體简体!@#$";
System.out.printf("Str='%s'\n", str);
```
#### Byte array to hex string
使用範例代碼:<br/>
```java
System.out.printf("Str='%s'\n", str);
byte b[] = str.getBytes("Unicode");
System.out.printf("Hex string(Little-endian): 0x%s\n", HexByteKit.Byte2Hex(b));
System.out.printf("Hex string(Big-endian): 0x%s\n", HexByteKit.Byte2Hex(b,1));
System.out.printf("Hex string(Byte sep=':'): 0x%s\n", HexByteKit.Byte2Hex(b,":"));
System.out.printf("Hex string(Little-endian, offset=2 bytes): 0x%s\n", HexByteKit.Byte2Hex(b, 2, b.length, "", 0));
System.out.printf("Hex string(Big-endian, offset=2 bytes): 0x%s\n", HexByteKit.Byte2Hex(b, 2, b.length, "", 1));
```