The try-with-resources statement is a try statement that declares one or more resources. A resource is an object that must be closed after the program is finished with it. The try-with-resources statement ensures that each resource is closed at the end of the statement. Any object that implements java.lang.AutoCloseable, which includes all objects which implement java.io.Closeable, can be used as a resource.

try-with-resources 语句是一个 try 语句声明了一个或多个资源。资源就是一个必须在程序结束时关闭的对象。try-with-resources 语句可以确保每一个对象在语句结束的矢口被关闭。任何一个实现了 java.lang.AutoCloseable 接口的对象，也包括所有实现了 java.io.Closeable 接口的对象，都可以作为资源使用。

The following example reads the first line from a file. It uses an instance of BufferedReader to read data from the file. BufferedReader is a resource that must be closed after the program is finished with it:

下面的例子是从文件中读取第一行。它使用 BufferedReader 实例从文件中读取数据。BufferedReader 是一个程序结束时必须关闭的资源：

```java
static String readFirstLineFromFile(String path) throws IOException {
    try (BufferedReader br =
                   new BufferedReader(new FileReader(path))) {
        return br.readLine();
    }
}
```

In this example, the resource declared in the try-with-resources statement is a BufferedReader. The declaration statement appears within parentheses immediately after the try keyword. The class BufferedReader, in Java SE 7 and later, implements the interface java.lang.AutoCloseable. Because the BufferedReader instance is declared in a try-with-resource statement, it will be closed regardless of whether the try statement completes normally or abruptly (as a result of the method BufferedReader.readLine throwing an IOException).

这个例子中，try-with-resources 语句中声明的资源是一个 BufferedReader。声明语句放在 try 关键字后面的括号中。BufferReader 类，在 Java SE 7 及更高的版本中，实现了 java.lang.AutoCloseable 接口。因为 BufferedReader 实例在 try-with-resources 语句中声明，所以无论 try 语句是正常还是意外（由于方法 BufferedReader.readLine 抛出了 IOException）结束。

Prior to Java SE 7, you can use a finally block to ensure that a resource is closed regardless of whether the try statement completes normally or abruptly. The following example uses a finally block instead of a try-with-resources statement:

在 Java SE 7 之前，你可以使用 finally 代码块来确保无论在 try 语句正常或者意外结束时都能关闭资源。下面的例子使用 finally 代码块来替代 try-with-resources 语句：

```java
static String readFirstLineFromFileWithFinallyBlock(String path)
                                                     throws IOException {
    BufferedReader br = new BufferedReader(new FileReader(path));
    try {
        return br.readLine();
    } finally {
        if (br != null) br.close();
    }
}
```

However, in this example, if the methods readLine and close both throw exceptions, then the method readFirstLineFromFileWithFinallyBlock throws the exception thrown from the finally block; the exception thrown from the try block is suppressed. In contrast, in the example readFirstLineFromFile, if exceptions are thrown from both the try block and the try-with-resources statement, then the method readFirstLineFromFile throws the exception thrown from the try block; the exception thrown from the try-with-resources block is suppressed. In Java SE 7 and later, you can retrieve suppressed exceptions; see the section Suppressed Exceptions for more information.

但是，在这个例子中，如果 readLine 方法和 close 方法都抛出异常，方法 readFirstLineFromFileWithFinallyBlock 就会将 finally 代码块中抛出的异常抛出；try 代码块中排除的异常会被抑制而不抛出。相反的，在 readFirstLineFromFile 例子中，如果 try 代码块和 try-with-resources 语句都抛出异常，readFirstLineFromFile 方法会将 try 代码块中抛出的异常抛出；try-with-resources 语句中的异常会被抑制而不抛出。在 Java SE 7 及更新的版本中，你可以获取被抑制的异常；在 Suppered Exception 小节中查看更多信息。

You may declare one or more resources in a try-with-resources statement. The following example retrieves the names of the files packaged in the zip file zipFileName and creates a text file that contains the names of these files:

你可以在一个 try-with-resources 语句中声明多个资源。在下面的例子中，程序会获取打包在名为 zipFileName 的 zip 文件中所有的文件名，并创建一个新的文本文件来保存这些文件名：

```java
public static void writeToFileZipFileContents(String zipFileName,
                                           String outputFileName)
                                           throws java.io.IOException {

    java.nio.charset.Charset charset =
         java.nio.charset.StandardCharsets.US_ASCII;
    java.nio.file.Path outputFilePath =
         java.nio.file.Paths.get(outputFileName);

    // Open zip file and create output file with 
    // try-with-resources statement

    try (
        java.util.zip.ZipFile zf =
             new java.util.zip.ZipFile(zipFileName);
        java.io.BufferedWriter writer = 
            java.nio.file.Files.newBufferedWriter(outputFilePath, charset)
    ) {
        // Enumerate each entry
        for (java.util.Enumeration entries =
                                zf.entries(); entries.hasMoreElements();) {
            // Get the entry name and write it to the output file
            String newLine = System.getProperty("line.separator");
            String zipEntryName =
                 ((java.util.zip.ZipEntry)entries.nextElement()).getName() +
                 newLine;
            writer.write(zipEntryName, 0, zipEntryName.length());
        }
    }
}
```

In this example, the try-with-resources statement contains two declarations that are separated by a semicolon: ZipFile and BufferedWriter. When the block of code that directly follows it terminates, either normally or because of an exception, the close methods of the BufferedWriter and ZipFile objects are automatically called in this order. Note that the close methods of resources are called in the opposite order of their creation.

这个例子中，try-with-resources 语句包含了两个用分号隔开的声明：ZipFile 和 BufferedWriter。紧随气候的代码块无论是正常还是由于异常终止时，BufferedWriter 和 ZipFile 对象的 close 方法都会按照顺序被调用。需要注意的是，资源的技术方法调用的顺序和他们被创建时的顺寻正好相反。

The following example uses a try-with-resources statement to automatically close a java.sql.Statement object:

下面的例子中使用 try-with-resources 语句自动关闭一个 java.sql.Statement 对象：

```java
public static void viewTable(Connection con) throws SQLException {

    String query = "select COF_NAME, SUP_ID, PRICE, SALES, TOTAL from COFFEES";

    try (Statement stmt = con.createStatement()) {
        ResultSet rs = stmt.executeQuery(query);

        while (rs.next()) {
            String coffeeName = rs.getString("COF_NAME");
            int supplierID = rs.getInt("SUP_ID");
            float price = rs.getFloat("PRICE");
            int sales = rs.getInt("SALES");
            int total = rs.getInt("TOTAL");

            System.out.println(coffeeName + ", " + supplierID + ", " + 
                               price + ", " + sales + ", " + total);
        }
    } catch (SQLException e) {
        JDBCTutorialUtilities.printSQLException(e);
    }
}
```

The resource java.sql.Statement used in this example is part of the JDBC 4.1 and later API.

这个例子中使用的 java.sql.Statement 资源是 JDBC 4.1 及其更新版本的 API 。

Note: A try-with-resources statement can have catch and finally blocks just like an ordinary try statement. In a try-with-resources statement, any catch or finally block is run after the resources declared have been closed.

注意：和一个普通的 try 语句一样，一个 try-with-resources 语句可以包含 catch 和 finally 代码块。在 try-with-resources 语句中，catch 或者 finally 代码块都是在资源被关闭后才执行的。

#### Suppressed Exceptions

#### 抑制的异常

An exception can be thrown from the block of code associated with the try-with-resources statement. In the example writeToFileZipFileContents, an exception can be thrown from the try block, and up to two exceptions can be thrown from the try-with-resources statement when it tries to close the ZipFile and BufferedWriter objects. If an exception is thrown from the try block and one or more exceptions are thrown from the try-with-resources statement, then those exceptions thrown from the try-with-resources statement are suppressed, and the exception thrown by the block is the one that is thrown by the writeToFileZipFileContents method. You can retrieve these suppressed exceptions by calling the Throwable.getSuppressed method from the exception thrown by the try block.

try-with-resources 语句关联的代码块可以抛出异常。在例子 writeToFileZipFileContents 中，try 代码块可能会抛出异常，try-with-resources 语句在关闭 ZipFile 和 BufferedWriter 对象时可能最多会抛出两个异常。当 try 代码块抛出一个异常的同时 try-with-resources 语句也抛出至少一个异常，此时 try-with-resources 语句抛出的异常会被抑制，writeToFileZipFileContents 方法会将 try 代码块中抛出的异常抛出。你可以通过调用 try 代码块中抛出的异常的 Throwable.getSuppressed 方法来获取这个被抑制的异常。

#### Classes That Implement the AutoCloseable or Closeable Interface

#### 实现了 AutoCloseable 或者 Closeable 接口的类

See the Javadoc of the AutoCloseable and Closeable interfaces for a list of classes that implement either of these interfaces. The Closeable interface extends the AutoCloseable interface. The close method of the Closeable interface throws exceptions of type IOException while the close method of the AutoCloseable interface throws exceptions of type Exception. Consequently, subclasses of the AutoCloseable interface can override this behavior of the close method to throw specialized exceptions, such as IOException, or no exception at all.

查看 AutoCloseable 和 Closeable 接口的 Javadoc，可以看到实现了这些接口的类。Closeable 接口继承了 AutoCloseable 接口。Closeable 接口中的 close 方法会抛出 IOException，而 AutoCloseable 接口中的 close 方法抛出的是 Exception。所以，AuotCloseable 接口的子类可以重写 close 方法的行为来抛出更具体的异常，例如 IOException，或者更本不抛出异常。