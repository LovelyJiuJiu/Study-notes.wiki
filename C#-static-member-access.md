C# 访问静态属性或静态方法同 Java 相比有着明显的不同，C# 不允许通过对象实例来访问静态属性或静态方法.

```c#
public class BluePrint
{
   public static string BluePrintCreatorName;
}

// Access static member
BluePrint.BluePrintCreatorName; // Work

BluePrint print = new BluePrint();
print.BluePrintCreatorName; // Cannot work

```

C# 之所以选择这种方式，是为了帮助开发人员编写出更加清晰的代码.

如下面的 Java 代码
```Java

Thread thread = new MyWorkerThread();
thread.start();
thread.sleep(5000);

```
乍一看，看起来最后一行要求 thread 休眠五秒钟。但是，Thread.sleep方法实际上是static，它会使当前线程休眠。
于是在C＃中，要求静态属性或方法通过类而不是实例调用有助于防止像这样编写误导性代码。

尽管在 Java 中允许通过类实例访问静态成员，但在 Java 编码约定中不建议这样做。

`"Avoid using an object to access a class (static) variable or method. Use a class name instead..."`
