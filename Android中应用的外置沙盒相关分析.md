基于Android R版本的代码进行分析，R版本开始，外置存储的管理也按照沙盒的方式进行管理

在App中通过Context的接口：
public File getExternalFilesDir(String type) 
可以获取到外部沙盒的文件，从而对外部的文件进行操作。
![](https://github.com/applematrix/android-doc/blob/master/images/storage/%E5%BA%94%E7%94%A8%E8%AE%BF%E9%97%AE%E6%B2%99%E7%9B%92%E7%9A%84%E5%85%A5%E5%8F%A3.png)

