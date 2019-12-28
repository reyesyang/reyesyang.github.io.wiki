The previous sections described how to construct the try, catch, and finally code blocks for the writeList method in the ListOfNumbers class. Now, let's walk through the code and investigate what can happen.

前面的小节中讲了如何在 ListOfNumbers 类的 writeList 方法中使用 try，catch 和 finally 代码块。现在，我们浏览一遍代码来看看究竟发生了什么。

When all the components are put together, the writeList method looks like the following.

当把所有语句放到一起好后，writeList 方法看起来是这样的：

```java
public void writeList() {
    PrintWriter out = null;

    try {
        System.out.println("Entering" + " try statement");

        out = new PrintWriter(new FileWriter("OutFile.txt"));
        for (int i = 0; i < SIZE; i++) {
            out.println("Value at: " + i + " = " + list.get(i));
        }
    } catch (IndexOutOfBoundsException e) {
        System.err.println("Caught IndexOutOfBoundsException: "
                           +  e.getMessage());
                                 
    } catch (IOException e) {
        System.err.println("Caught IOException: " +  e.getMessage());
                                 
    } finally {
        if (out != null) {
            System.out.println("Closing PrintWriter");
            out.close();
        } 
        else {
            System.out.println("PrintWriter not open");
        }
    }
}
```

As mentioned previously, this method's try block has three different exit possibilities; here are two of them.

像前面提到的，try 代码块由三种不同的退出可能性；下面是其中的两个。

1. Code in the try statement fails and throws an exception. This could be an IOException caused by the new FileWriter statement or an IndexOutOfBoundsException caused by a wrong index value in the for loop.
1. Everything succeeds and the try statement exits normally.
Let's look at what happens in the writeList method during these two exit possibilities.

1. try 语句执行失败并且抛出异常。这可能是 new FileWriter 引起的 IOException 或着是 for 循环中由于错误的下标值而抛出的 IndexOutOfBoundsException 语句。
1. 所有都执行成功，try 语句正常退出。

我们看看这两种情况下 writeList 方法究竟会发生什么。

#### Scenario 1: An Exception Occurs

#### 情景 1：发生了异常

The statement that creates a FileWriter can fail for a number of reasons. For example, the constructor for the FileWriter throws an IOException if the program cannot create or write to the file indicated.

创建一个 FileWriter 的语句可能由于很多种原因而失败。例如，当程序不能创建或者写入程序指定的文件时，FileWriter 构造函数会抛出 IOException。

When FileWriter throws an IOException, the runtime system immediately stops executing the try block; method calls being executed are not completed. The runtime system then starts searching at the top of the method call stack for an appropriate exception handler. In this example, when the IOException occurs, the FileWriter constructor is at the top of the call stack. However, the FileWriter constructor doesn't have an appropriate exception handler, so the runtime system checks the next method — the writeList method — in the method call stack. The writeList method has two exception handlers: one for IOException and one for IndexOutOfBoundsException.

当程序抛出 IOException 是，系统立刻停止执行 try 代码块；方法调用没有执行完成。系统开始从方法调用栈的顶部搜索合适的异常处理器。在这个例子中，当 IOException 发生时，FileWriter 构造函数在调用栈的顶部。但是，FileWriter 构造函数没有异常处理器，所以系统检查下一个方法 -- writeList 方法 -- 在方法调用栈中。writeList 方法有两个异常处理器：一个用来处理 IOException，而另一个用来处理 IndexOutOfBoundsException。

The runtime system checks writeList's handlers in the order in which they appear after the try statement. The argument to the first exception handler is IndexOutOfBoundsException. This does not match the type of exception thrown, so the runtime system checks the next exception handler — IOException. This matches the type of exception that was thrown, so the runtime system ends its search for an appropriate exception handler. Now that the runtime has found an appropriate handler, the code in that catch block is executed.

系统按照他们在 try 语句后面出现的顺序来检查 writeList 的处理器。第一个异常处理器的参数是 IndexOutOfBoundsException。和抛出的异常类型不匹配，系统检查下一个异常处理器 -- IOException。这个和抛出的异常匹配，所以系统终止对异常处理器的搜索。现在系统已经找到了合适的处理器，catch 中的代码被执行。

After the exception handler executes, the runtime system passes control to the finally block. Code in the finally block executes regardless of the exception caught above it. In this scenario, the FileWriter was never opened and doesn't need to be closed. After the finally block finishes executing, the program continues with the first statement after the finally block.

异常处理器中的代码执行完成后，系统将控制权转交给 finally 代码块。不管上面捕获了什么异常，finally 代码块都会执行。在这个场景中，FileWriter 从没被打开过，所以不需要关闭。当 finally 代码块执行结束后，程序继续执行 finally 代码块后的第一条语句。

Here's the complete output from the ListOfNumbers program that appears when an IOException is thrown.

下面是当 ListOfNumbers 程序抛出 IOException 时的完整输出。

> Entering try statement
> Caught IOException: OutFile.txt
> PrintWriter not open 

The boldface code in the following listing shows the statements that get executed during this scenario:

下面代码中的粗体字是这个场景下执行的代码：

```java
public void writeList() {
   PrintWriter out = null;

    try {
        System.out.println("Entering try statement");
        out = new PrintWriter(new FileWriter("OutFile.txt"));
        for (int i = 0; i < SIZE; i++)
            out.println("Value at: " + i + " = " + list.get(i));
                               
    } catch (IndexOutOfBoundsException e) {
        System.err.println("Caught IndexOutOfBoundsException: "
                           + e.getMessage());
                                 
    } catch (IOException e) {
        System.err.println("Caught IOException: " + e.getMessage());
    } finally {
        if (out != null) {
            System.out.println("Closing PrintWriter");
            out.close();
        } 
        else {
            System.out.println("PrintWriter not open");
        }
    }
}
```

#### Scenario 2: The try Block Exits Normally

#### 情景 2：try 代码块正常退出

In this scenario, all the statements within the scope of the try block execute successfully and throw no exceptions. Execution falls off the end of the try block, and the runtime system passes control to the finally block. Because everything was successful, the PrintWriter is open when control reaches the finally block, which closes the PrintWriter. Again, after the finally block finishes executing, the program continues with the first statement after the finally block.

在这个情景下，try 代码块中的所有语句都成功执行，并且没有抛出异常。在 try 代码块的结尾处，系统将控制权转交给 finally 代码块。因为前面都执行成功，当执行到 finally 中的代码时，PrintWriter 是打开的，所以它会被关闭掉。同样的，在 finally 代码执行完毕后，程序会继续执行 finally 代码块后面的第一个语句。 

Here is the output from the ListOfNumbers program when no exceptions are thrown.

下面是 ListOfNumbers 程序在没有异常抛出时的输出。

> Entering try statement
> Closing PrintWriter

The boldface code in the following sample shows the statements that get executed during this scenario.

下面例子中的粗体字是这个场景下执行的代码。

```java
public void writeList() {
    PrintWriter out = null;
    try {
        System.out.println("Entering try statement");
        out = new PrintWriter(new FileWriter("OutFile.txt"));
        for (int i = 0; i < SIZE; i++)
            out.println("Value at: " + i + " = " + list.get(i));
                  
    } catch (IndexOutOfBoundsException e) {
        System.err.println("Caught IndexOutOfBoundsException: "
                           + e.getMessage());

    } catch (IOException e) {
        System.err.println("Caught IOException: " + e.getMessage());
                                 
    } finally {
        if (out != null) {
            System.out.println("Closing PrintWriter");
            out.close();
        } 
        else {
            System.out.println("PrintWriter not open");
        }
    }
}
```