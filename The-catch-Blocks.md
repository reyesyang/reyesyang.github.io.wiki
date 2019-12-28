You associate exception handlers with a try block by providing one or more catch blocks directly after the try block. No code can be between the end of the try block and the beginning of the first catch block.

你可通过提供一个或多个 catch 语句块来给 try 语句块关联异常处理器。try 语句块后面和第一个 catch 语句块之间不能由其他的代码。

```java
try {

} catch (ExceptionType name) {

} catch (ExceptionType name) {

}
```

Each catch block is an exception handler that handles the type of exception indicated by its argument. The argument type, ExceptionType, declares the type of exception that the handler can handle and must be the name of a class that inherits from the Throwable class. The handler can refer to the exception with name.

每一个 catch 语句块可以处理他们参数中指定类型的异常。参数类型，异常类型，声明了处理器可以处理的异常类型，必须是一个继承了 Throwable 的类。处理器可以通过名称来引用异常。

The catch block contains code that is executed if and when the exception handler is invoked. The runtime system invokes the exception handler when the handler is the first one in the call stack whose ExceptionType matches the type of the exception thrown. The system considers it a match if the thrown object can legally be assigned to the exception handler's argument.

catch 语句块中的代码在异常处理器被调用时执行。当处理器是调用栈中第一个和抛出的异常类型匹配的处理器时，这个处理器就会被执行。如果抛出的异常可以合法的赋值给异常处理器的参数，系统就认为是匹配的。

The following are two exception handlers for the writeList method:

下面是 writeList 方法的两个异常处理器：

```java
try {

} catch (IndexOutOfBoundsException e) {
    System.err.println("IndexOutOfBoundsException: " + e.getMessage());
} catch (IOException e) {
    System.err.println("Caught IOException: " + e.getMessage());
}
```

Exception handlers can do more than just print error messages or halt the program. They can do error recovery, prompt the user to make a decision, or propagate the error up to a higher-level handler using chained exceptions, as described in the Chained Exceptions section.

异常处理器可不仅仅是用来打印错误消息和中断程序的。他们可以用来从错误中恢复，提示用户来做出决定，或者使用链式异常将错误传播给更高一层的处理器，我们会在 Chained Exceptions 章节学写。

### Catching More Than One Type of Exception with One Exception Handler
### 一个异常处理器捕获多种类型的异常

In Java SE 7 and later, a single catch block can handle more than one type of exception. This feature can reduce code duplication and lessen the temptation to catch an overly broad exception.

在 Java SE 7 及之后，我们可以在一个异常处理器中捕获多种类型的异常。这个可以减少代码重复，并且减轻捕获一个更宽泛异常的诱惑。

In the catch clause, specify the types of exceptions that block can handle, and separate each exception type with a vertical bar (|):

在 catch 语句中，指定代码块可以处理的异常类型，并使用竖线（|）将他们隔开：

```java
catch (IOException|SQLException ex) {
    logger.log(ex);
    throw ex;
}
```

Note: If a catch block handles more than one exception type, then the catch parameter is implicitly final. In this example, the catch parameter ex is final and therefore you cannot assign any values to it within the catch block.

注意：如果一个代码块用来处理多种异常类型，catch 语句的参数隐式为 final 的。在上面的例子中，catch 的参数 ex 是 final 的，因此你不能在 catch 语句中给他重新赋值。

