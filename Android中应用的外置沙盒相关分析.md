基于Android R版本的代码进行分析，R版本开始，外置存储的管理也按照沙盒的方式进行管理

在App中通过Context的接口：
public File getExternalFilesDir(String type) 
可以获取到外部沙盒的文件，从而对外部的文件进行操作。
