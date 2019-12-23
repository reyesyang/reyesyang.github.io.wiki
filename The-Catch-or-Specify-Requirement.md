https://docs.oracle.com/javase/tutorial/essential/exceptions/catchOrDeclare.html

Valid Java programming language code must honor the Catch or Specify Requirement. This means that code that might throw certain exceptions must be enclosed by either of the following:

有效的 Java 代码必须遵守异常捕获或指定的要求。这意味着可能抛出异常的代码必须被下面扩起来：

A try statement that catches the exception. The try must provide a handler for the exception, as described in Catching and Handling Exceptions.

一个捕获异常的 try 语句。这个 try 语句必须提供一个异常的 handler，像 Catching and Handling Exception 章节描述的一样。

A method that specifies that it can throw the exception. The method must provide a throws clause that lists the exception, as described in Specifying the Exceptions Thrown by a Method.
Code that fails to honor the Catch or Specify Requirement will not compile.

一个声明了会抛出的异常的方法。方法提供一个 throws 语句块列出异常，正如 Specifiying the Exceptions Thrown By a Method 章节描述的一样。违反了捕获或者指定要求的代码将不能编译。

Not all exceptions are subject to the Catch or Specify Requirement. To understand why, we need to look at the three basic categories of exceptions, only one of which is subject to the Requirement.

不是所有的异常都必须捕获或者指定。要搞清楚原因，我们需要先看看这三种类型的异常，只有一种受约束。

#### The Three Kinds of Exceptions 三种异常

The first kind of exception is the checked exception. These are exceptional conditions that a well-written application should anticipate and recover from. For example, suppose an application prompts a user for an input file name, then opens the file by passing the name to the constructor for java.io.FileReader. Normally, the user provides the name of an existing, readable file, so the construction of the FileReader object succeeds, and the execution of the application proceeds normally. But sometimes the user supplies the name of a nonexistent file, and the constructor throws java.io.FileNotFoundException. A well-written program will catch this exception and notify the user of the mistake, possibly prompting for a corrected file name.

第一种异常是受检异常。这是良好的程序应该提前预防和能后恢复的意外条件，例如程序提示用户输入一个文件名，然后将这个文件名传给 java.io.FileReader 的构造函数来打开这个文件。正常情况下，用户提供的是一个存在的，并且可以读取的文件，所以 FileReader 的构造函数能够成功执行，整个程序也能正常执行。但是当用户提供了一个不存在的文件名称是，构造函数会抛出 java.io.FileNotFoundException。一个好的程序应该捕获这个异常，然后提示用户这个错误，让其修改文件名。

Checked exceptions are subject to the Catch or Specify Requirement. All exceptions are checked exceptions, except for those indicated by Error, RuntimeException, and their subclasses.

受检异常需要捕获或者指定声明。所有的异常都是受检异常，除过 Error，RuntimeException 和他们的子类。

The second kind of exception is the error. These are exceptional conditions that are external to the application, and that the application usually cannot anticipate or recover from. For example, suppose that an application successfully opens a file for input, but is unable to read the file because of a hardware or system malfunction. The unsuccessful read will throw java.io.IOError. An application might choose to catch this exception, in order to notify the user of the problem — but it also might make sense for the program to print a stack trace and exit.

第二种异常是错误。他们是程序外发生的意外情况，程序通常不能预防并且恢复。例如，假设程序已经打开文件准备写入，但是由于硬件或系统故障导致文件不能读取。这时读取文件会抛出 java.io.IOError。程序可能会选择捕获这个异常，这样可以提醒用户这个问题 - 但是程序打印出调用栈后退出也是合理的。

Errors are not subject to the Catch or Specify Requirement. Errors are those exceptions indicated by Error and its subclasses.

错误不需要捕获或者指定声明。错误是由 Error 以及它的子类表示的异常。

The third kind of exception is the runtime exception. These are exceptional conditions that are internal to the application, and that the application usually cannot anticipate or recover from. These usually indicate programming bugs, such as logic errors or improper use of an API. For example, consider the application described previously that passes a file name to the constructor for FileReader. If a logic error causes a null to be passed to the constructor, the constructor will throw NullPointerException. The application can catch this exception, but it probably makes more sense to eliminate the bug that caused the exception to occur.

第三种异常是运行时异常。它们是程序内部的异常情况，时序通常不能预防或者从中恢复。通常是程序 bug，例如逻辑错误或者 API 使用错误。举例来说，回想下前面说的那个传文件名给 FileReader 构造方法的程序。如果一个逻辑错误导致把 null 传给了构造函数，构造函数就会抛出 NullPointerException。程序当然可以捕获这个异常，但是修复导致这个异常发生的 bug 才是更合适的处理方式。

Runtime exceptions are not subject to the Catch or Specify Requirement. Runtime exceptions are those indicated by RuntimeException and its subclasses.

运行时异常不需要捕获或者指定声明。运行时异常是由 RuntimeException 及它的子类表示的异常。

Errors and runtime exceptions are collectively known as unchecked exceptions.

错误和运行时异常统称为非受检异常。

#### Bypassing Catch or Specify 绕过异常捕获或指定

Some programmers consider the Catch or Specify Requirement a serious flaw in the exception mechanism and bypass it by using unchecked exceptions in place of checked exceptions. In general, this is not recommended. The section Unchecked Exceptions — The Controversy talks about when it is appropriate to use unchecked exceptions.

部分程序员认为捕获或者指定异常是异常机制中的重大设计缺陷，所以他们用非受检异常来替代受检异常来绕过它。一般来说，我们并不推荐这样。在非受检异常章节 - 讨论何时应该使用非受检异常。
