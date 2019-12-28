The previous section showed how to write an exception handler for the writeList method in the ListOfNumbers class. Sometimes, it's appropriate for code to catch exceptions that can occur within it. In other cases, however, it's better to let a method further up the call stack handle the exception. For example, if you were providing the ListOfNumbers class as part of a package of classes, you probably couldn't anticipate the needs of all the users of your package. In this case, it's better to not catch the exception and to allow a method further up the call stack to handle it.

前面的章节中，我们展示了如何给 ListOfNumbers 类的 writeList 方法写一个异常处理器。有时候，捕获代码中抛出的异常是合适的。但在其他情况下，让调用栈上方的方法来处理异常会更好一些。例如，如果你将 ListOfNumbers 类作为一个包提供出去，已也许不能预料到所有使用你这个包的用户的需求。这种情况下，不要捕获异常，而是让调用栈上方的代码去处理它会更好一些。

If the writeList method doesn't catch the checked exceptions that can occur within it, the writeList method must specify that it can throw these exceptions. Let's modify the original writeList method to specify the exceptions it can throw instead of catching them. To remind you, here's the original version of the writeList method that won't compile.

如果 writeList 方法没有捕获它里面抛出的受检异常，那么 writeList 方法必须指定它可以抛出的异常。我们修改下原来的 writeList，并指定它可以抛出的异常，而不是捕获他们。提醒一下你，这个原始版本的 writeList 方法不能编译。

```java
public void writeList() {
    PrintWriter out = new PrintWriter(new FileWriter("OutFile.txt"));
    for (int i = 0; i < SIZE; i++) {
        out.println("Value at: " + i + " = " + list.get(i));
    }
    out.close();
}
```

To specify that writeList can throw two exceptions, add a throws clause to the method declaration for the writeList method. The throws clause comprises the throws keyword followed by a comma-separated list of all the exceptions thrown by that method. The clause goes after the method name and argument list and before the brace that defines the scope of the method; here's an example.

指定 writeList 方法会抛出两个异常，给 writeList 方法的声明语句添加一个 throws 子句。throws 子句包含一个 throws 关键字，后面跟着用逗号隔开的所有该方法可以抛出的异常。子句在方法名和参数列表之后，同时在定义方法作用域的括号前面；示例如下。
 
```java
public void writeList() throws IOException, IndexOutOfBoundsException {
```

Remember that IndexOutOfBoundsException is an unchecked exception; including it in the throws clause is not mandatory. You could just write the following.

记住 IndexOutOfBoundsException 是一个非受检异常；不用必须在 throws 子句中包含它。你可以像下面一样写：

```java
public void writeList() throws IOException {
```