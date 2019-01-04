##  编写 Windows窗体应用程序 

[VS2013 C++ /CLR WinForm 之一 编写 Windows窗体应用程序](https://blog.csdn.net/wgf5845201314/article/details/78158437)

## 在VS中添加lib

1.[在VS中添加lib的三种方法](https://blog.csdn.net/xiaohuh421/article/details/7476485)

2.在VS工程中，添加c/c++工程中外部头文件及库的基本步骤：

打开VS2015项目，在类视图---项目名---右击选择“属性"

vc++目录——>包含目录，对所有项目以及未来新建的项目都有效

c/c++——>常规——>附加包含目录，仅对当前项目有效

添加工程的头文件目录：c/c++---常规---附加包含目录：加上头文件存放目录。

添加文件引用的lib静态库路径：链接器---常规---附加库目录：加上lib文件存放目录。

然后添加工程引用的lib文件名：链接器---输入---附加依赖项：加上lib文件名。有多个lib以空格隔开，等同于  “#pragma comment(lib, “xxx.lib”)”   语句。

添加工程引用的dll动态库：把引用的dll放到工程的可执行文件所在的目录下。

## fatal error LNK2005: 

https://docs.microsoft.com/en-us/cpp/build/reference/force-force-file-output?view=vs-2017

使用 /FORCE:MULTIPLE 创建输出文件，无论LINK是否为符号找到多个定义。

## fatal error LNK4006: 

在项目->属性->链接器->命令行->附加选项中加 /IGNORE:4006 

## fatal error LNK1169: 找到一个或多个多重定义的符号

在项目->属性->链接器->命令行->附加选项中加   /force  