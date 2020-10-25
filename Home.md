# Kotlin 学习笔记
## Android
### 广播
Android 中广播分为：
- 标准广播：完全异步执行的广播，所有的接收者几乎同一时刻收到广播，没有先后顺序，此种广播不可被截断。
- 有序广播：同步执行的广播，同一时刻只能有一个接收者能够收到这条广播，这个接收者处理完以后广播才会继续传递。优先级高的接收者可以截断广播，这样后面的接收者就无法收到广播了。

注册广播：
- 动态注册：在代码中注册。动态注册的 BroadcastReceiver 一定要取消注册才行。
- 静态注册：在 AndroidManifest.xml 中注册

隐式广播：没有具体指定发送给哪个应用程序的广播，大多数系统广播属于隐式广播。在 Android 8.0 系统后，所有的隐式广播都不允许使用静态注册的方式来接收了，只要少数特殊的系统广播目前仍然允许使用静态注册的方式来接收。

### 持久化
#### 文件存储
`Context.openFileOutput()` 方法可以用于将数据存储到指定的文件中：
* 第一个参数：文件名（不包含路径），所有文件默认存到 `/data/data/<pakage name>/files/` 目录下
* 第二个参数：文件操作模式
  * MODE_PRIVATE：当指定相同文件名时，所写入的内容会覆盖原文件中的内容
  * MODE_APPEND：如果文件已存在，就往文件追加内容，不存在就创建新文件

`Context.openFileInput()` 方法用于从文件中读取数据

#### SharedPreferences
SharedPreferences 文件都是存放在 `/data/data/<pakcage name>/shared_prefs/` 目录下。

Context 类的 `getSharedPreferences()` 方法接收两个参数：
* 第一个参数：SharedPreferences 文件名称
* 第二个参数：操作模式，目前只有 `MODE_PRIVATE`，表示只有当前的应用程序才可以对这个 SharedPreferences 文件进行读写。

Activity 类的 `getPreferences()` 方法只接收一个参数：操作模式。因为这个方法自动将当前 Activity 的类名作为 SharedPreferences 的文件名。

## Kotlin
### Lambda
`{参数名1: 参数类型, 参数名2: 参数类型 -> 函数体}`

函数体最后一行代码会自动作为 Lambda 表达式的返回值。

Lambda 表达式简化过程：
1. 当 Lambda 参数是函数的最后一个参数时，可以将 Lambda 表达式移到函数括号的后面
  ```
  val maxLengthFruit = list.maxBy({ fruit: String -> fruit.length })
  ```
  可转换成：
  ```
  val maxLengthFruit = list.maxBy() { fruit: String -> fruit.length }
  ```
2. 如果 Lambda 参数是函数的唯一一个参数的话，可以将函数的括号省略。上面的代码可以简化成：
  ```
  val maxLengthFruit = list.maxBy { fruit: String -> fruit.length }
  ```
3. 由于 Kotlin 的类型推到机制，Lambda 表达式中的参数列表在大多数情况下可以不必声明参数类型。上面的代码可以简化成：
  ```
  val maxLengthFruit = list.maxBy { fruit -> fruit.length }
  ```
4. 当 Lambda 表达式的参数列表只有一个参数时，也不必声明参数名，可以使用 `it` 关键字来替代。上面的代码可以简化成：
  ```
  val maxLengthFruit = list.maxBy { it.length }
  ```

### 扩展函数
在不修改某个类的源码的情况下，向这个类添加新的函数。<br>
定义扩展函数在函数名前面加一个 `ClassName.` 的语法结构，就表示将该函数添加到指定类当中了。如：
```
fun String.lettersCount(): Int {
    // 自定义的逻辑
}
```
即向 String 类添加了一个 lettersCount 方法，然后一个字符串对象可以直接使用这个方法：
```
val count = "ABC123ABC!@#".lettersCount()
```

### Kotlin 标准函数

* apply
* with
* run

### Kotlin 内置扩展函数
* use：保证在 Lambda 表达式中的代码全部执行完以后自动将外层的流关闭，这样就不需要再编写一个 `finally` 手动去关闭流了
  ```
  fun save(inputText: String) {
      val output = openFileOutput("file_test", Context.MODE_APPEND)
      val writer = BufferedWriter(OutputStreamWriter(output))
      writer.use {
          it.write(inputText)
      }
  }
  ```

### 运算符重载
运算符重载使用的是 operator 关键字，只要在指定函数的前面加上 operator 关键字即可。如：
```
operator fun plus(obj: Obj): Obj {
    // 处理相加的逻辑
}
```
即给“+”运算符定义了重载。

语法糖表达式和实际调用函数对照表：
* `a + b` ==> `a. plus(b)`
* `a - b` ==> `a.minus(b)`
* `a * b` ==> `a.times(b)`
* `a / b` ==> `a.div(b)`
* `a % b` ==> `a.rem(b)`
* `a++` ==> `a.inc()`
* `a--` ==> `a.dec()`
* `+a` ==> `a.unaryPlus()`
* `-a` ==> `a.unaryMinus()`
* `!a` ==> `a.not()`
* `a==b` ==> `a.equals(b)`
* `a > b`, `a < b`, `a >= b`, `a <= b` ==> `a.compareTo(b)`
* `a..b` ==> `a.rangeTo(b)`
* `a[b]` ==> `a.get(b)`
* `a[b] = c` ==> `a.set(b, c)`
* `a in b` ==> `b.contains(a)`

### 高阶函数
如果一个函数接收另一个函数作为参数，或者返回值的类型是另一个函数，那么该函数就成为高阶函数。

高阶函数允许让函数类型的参数来决定函数的执行逻辑。

利用高阶函数实现 `apply` 的功能（给 Lambda 表达式提供一个指定的上下文，可以连续调用同一个对象的多个方法）：
```
// customFun 参数的类型是 ()，表示这个参数是一个函数类型。然后在 () 前面加了“StringBuilder.”，表示这个函数类型是定义到 StringBuilder 类中，这样调用 build 时传入的 Lambda 表达式将会自动拥有 StringBuilder 的上下文。
fun StringBuilder.build(customFun: StringBuilder.() -> Unit): StringBuilder {
    customFun()
    return this
}

fun main(){
    val list = listOf("Apple", "Banana", "Orange", "Pear", "Grape")
    val result = StringBuilder().build {
        append("Start eating fruits.\n")
        for (fruit in list) {
            append(fruit).append("\n")
        }
        append("Ate all fruits.")
    }
    println(result.toString())
}
```

### 内联函数
Lambda 表达式在底层被转换成了匿名类的实现方式，每调用一次 Lambda 表达式都会创建一个新的匿名类实例，这会造成额外的内存和性能开销。内联函数可以将使用 Lambda 表达式带来的运行时开销完全消除。

内联函数只需在定义高阶函数时加上 `inline` 关键字的声明即可。

Kotlin 编译器会将内联函数中的代码在编译的时候自动替换到调用它的地方，这样就不存在运行时的开销了。
1. Kotlin 编译器会将 Lambda 表达式中的代码替换到函数类型参数调用的地方。

   [[images/inline_fun_1.png]]

   此时的内联函数就相当于以下没有函数类型参数的方法了：

   ```java
   inline fun num1AndNum2(num1: Int, num2: Int): Int{
       val result = num1 + num2
       return result
   }
   ```

2. 将内联函数中的全部代码替换到函数调用的地方

   [[images/inline_fun_2.png]]

   最终的代码就变成了如下：

   ```java
   fun main() {
       val num1 = 100
       val num2 = 80
       val result = num1 + num2
   }
   ```

   因此内联函数是可以消除 Lambda 表达式所带来的运行时开销。

非内联函数只能进行局部返回，如下：
```
fun printString(str: String, block: (String) -> Unit) {
    println("printString begin")
    block(str)
    println("printString end")
}

fun main(){
    println("main start")
    val str = ""
    printString(str){ s -> 
        println("lambda start")
        if (s.isEmpty()) return@printString
        println(s)
        println("lambda end")
    }
    println("main end")
}
```
上述代码中 lambda 表达式中不能直接使用 `return`，而必须是 `return@printString`。当传入空字符串时，只会结束 lambda 表达式的执行，然后继续 `main` 里面的代码。

但是如果将 `printString` 定义成一个内联函数，就可以在 lambda 表达式中使用 `return`，不止 lambda 表达式中的代码不再执行了，连调用内联函数的外层方法也 return 了：
```
inline fun printString(str: String, block: (String) -> Unit) {
    println("printString begin")
    block(str)
    println("printString end")
}

fun main(){
    println("main start")
    val str = ""
    printString(str){ s -> 
        println("lambda start")
        if (s.isEmpty()) return
        println(s)
        println("lambda end")
    }
    println("main end")
}
```
因为内联函数在编译的时候，lambda 表达式中的代码会替换到调用它的地方，所以上面的代码就相当于：
```
fun main(){
    println("main start")
    val str = ""

    println("printString begin")
    println("lambda start")
    if (s.isEmpty()) return
    println(s)
    println("lambda end")
    println("printString end")

    println("main end")
}
```

#### noinline

如果一个高阶函数接收了两个或者更多函数类型的参数，但是我们又只想内联其中的一个 Lambda 表达式，可以使用 `noinline` 关键字，如下：
```
inline fun inlineTest(block1: () -> Unit, noinline block2: () -> Unit) {}
```
#### crossinline

如果在高阶函数中创建了另外的 Lambda 或者匿名类的实现，并且在这些实现中调用函数类型参数，此时将高阶函数声明成内联函数就一定会提示错误。因为内联函数的 Lambda 表达式中允许使用 `return` 关键字，和高阶函数的匿名类实现不允许使用 `return` 关键字造成冲突。使用 `crossinline` 关键字可以保证内联函数的 lambda 表达式中一定不会使用 `return` 关键字，这样冲突就不存在了。
```
inline fun runRunnable(crossinline block: () -> Unit) {
    val runnable = Runnable { 
        block()
    }
    runnable.run()
}
``` 