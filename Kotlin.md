# Kotlin 学习笔记
## Lambda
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

## 扩展函数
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

## Kotlin 标准函数

* apply
* with
* run

## Kotlin 内置扩展函数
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

## 运算符重载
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

## 高阶函数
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

## 内联函数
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

### noinline

如果一个高阶函数接收了两个或者更多函数类型的参数，但是我们又只想内联其中的一个 Lambda 表达式，可以使用 `noinline` 关键字，如下：
```
inline fun inlineTest(block1: () -> Unit, noinline block2: () -> Unit) {}
```
### crossinline

如果在高阶函数中创建了另外的 Lambda 或者匿名类的实现，并且在这些实现中调用函数类型参数，此时将高阶函数声明成内联函数就一定会提示错误。因为内联函数的 Lambda 表达式中允许使用 `return` 关键字，和高阶函数的匿名类实现不允许使用 `return` 关键字造成冲突。使用 `crossinline` 关键字可以保证内联函数的 lambda 表达式中一定不会使用 `return` 关键字，这样冲突就不存在了。
```
inline fun runRunnable(crossinline block: () -> Unit) {
    val runnable = Runnable { 
        block()
    }
    runnable.run()
}
``` 

`fun cvOf(vararg pairs: Pair<String, Any?>): ContentValues {}`，其中 `vararg` 对应的是 java 中的可变参数列表，`Any` 是 Kotlin 中所有类的共同基类，`Any?` 表示允许传入空值。

## 委托
### 类委托

将一个类的具体实现委托给另一个类去完成。当实现一个接口类时，大部分的方法实现可以调用已经实现了这个接口类的辅助对象的方法，少部分的方法实现由自己来重写，还可以加入一些自己独有的方法。

Kotlin 中委托使用的关键字是 `by`，只需要在接口声明后面使用 `by` 关键字，再加上受委托的辅助对象，如下：
```
class MySet<T>(val helperSet: HashSet<T>): Set<T> by helperSet {
    fun helloWorld() = println("Hello World")
    override fun isEmpty() = false
}
```
以上代码的意思就是：
1. 定义了一个泛型类 MySet<T>，该类实现 Set<T> 接口类
2. 这个泛型类接收一个参数是 HashSet<T> 对象（也是实现了 Set<T> 接口类的）
3. 对于 Set<T> 接口类中的方法都委托给 helperSet 这个辅助对象，也就是保持跟 helperSet 中的方法实现一致
4. MySet 类新增了一个自己定义的方法 `helloWorld()`
5. MySet 类重写的 Set<T> 接口类的 `isEmpty()` 方法，而不用辅助对象对 `isEmpty()` 方法的实现

### 委托属性
将一个属性（字段）的具体实现委托给另一个类去实现。

```
class MyClass {
    var p by Delegate()
}

class Delegate {
    var propValue: Any? = null

    // 第一个参数表示该 Delegate 类的委托功能可以在什么类中使用，这里写成 MyClass 表示仅可在 MyClass 类中使用
    // 第二个参数 KProperty<*> 是 Kotlin 中的一个属性操作类，可用于获取各种属性相关的值，虽然当前场景用不到，但是必须在方法参数上进行声明。<*> 表示不知道或者不关心泛型的具体类型
    operator fun getValue(myClass: MyClass, prop: KProperty<*>): Any? {
        return propValue
    }
    operator fun setValue(myClass: MyCalss, prop: KProperty<*>, value: Any?) {
        propValue = value
    }
}
```
以上代码将 p 属性的具体实现委托给了 Delegate 类去完成。
* 当调用 p 属性的时候会自动调用 Delegate 类的 `getValue()` 方法
* 当给 p 属性赋值的时候会自动调用 Delegate 类的 `setValue()` 方法

## infix

infix 允许将函数调用时的小数点、括号等计算机相关的语法去掉，从而使用一种更接近英语的语法来编写程序，让代码看起来更具有可读性。

如：
```
infix fun String.beginsWith(prefix: String) = startsWith(prefix)
```
这句代码：
1. 给 String 类添加了一个 `beginsWith` 的扩展方法，用于判断一个字符串是否是以某个指定参数开头的，它的内部就是调用 String 类的 `startsWith` 方法。
2. 前面加上 `infix` 关键字后，`beginsWith` 方法变成一个 infix 方法，这样除了传统的函数调用方式之外，还可以用一种特殊的语法糖格式调用 `beginsWith` 方法，如下：
```
if("Hello Kotlin" beginsWith "Hello") {
    // To do something
}
```
使用 infix 的限制：
1. infix 函数不能定义成顶层函数，必须是某个类的成员函数，可以使用扩展函数的方式将它定义到某个类中
2. infix 函数必须接收且只能接收一个参数，至于参数类型是没有限制的

## Thread

Kotlin 提供了 `thread` 函数开启线程，如下：
```
thread {
    // 编写具体的逻辑
}
```
这里的 thread 是一个 Kotlin 内置的顶层函数，只需要在 Lambda 表达式中编写具体的逻辑即可，连 `start()` 方法都不用调用，thread 函数在内部都帮我们处理好了。

## 泛型实化
泛型实化功能允许我们在泛型函数中获得泛型的实际类型。

1. 该函数必须是内联函数
2. 声明泛型的地方必须加上 `reified` 关键字
```
inline fun <reified T> getGenericType() = T::class.java
```

泛型协变和逆变？？？

## 协程
线程需要依靠操作系统的调度才能实现不同线程之间的切换，协程可以仅在编程语言的层面就能实现不同协程之间的切换。协程允许我们在单线程模式下模拟多线程编程的效果，代码执行时的挂起与恢复完全是由编程语言来控制的，和操作系统无关。

要使用协程功能，需要添加以下依赖库：
```
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:1.1.1"
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.1.1"
```

- `GlobalScope.launch` 函数可以创建一个协程的作用域，这样传递给 `launch` 函数的代码块就是在协程中运行的了。
- `delay()` 函数可以让当前协程延迟指定时间后再运行。它只会挂起当前协程，不会影响其他协程的运行。只能在协程的作用域或者其他挂起函数中调用。
- `runBlocking` 函数也可以创建一个协程的作用域，它可以保证在协程作用域内的所有代码和子协程没有全部执行完成之前一直阻塞当前线程。通常只在测试环境下使用，在正式环境中使用容易产生一些性能上的问题。
- `launch` 函数与 `GlobalScope.launch` 的区别是：
  - 只能在协程的作用域中才能调用
  - 会在当前协程的作用域下创建子协程。子协程的特点是如果外层作用域的协程结束了，该作用域下的所有子协程也会一同结束。
- `suspend` 关键字可以将任意函数声明成挂起函数，挂起函数之间都是可以相互调用的，这样就能在用 `suspend` 关键字修饰的函数内部调用 `delay` 这样的挂起函数了。
- `coroutineScope` 函数也是一个挂起函数，但是它会继承外部的协程作用域并创建一个子作用域。借助这个函数，局可以给任意的挂起函数提供协程作用域了。此外，`coroutineScope` 可以保证其作用域内的所有代码和子协程在全部执行完之前，一直阻塞当前协程。它只会阻塞当前协程，而 `runBlocking` 是会阻塞当前线程。
- `async` 函数能够创建一个新的子协程并返回一个 Deferred 对象，要想获取 `async` 函数代码块执行的结果，只需调用 Deferred 对象的 `await()` 方法即可。
- `withContext()` 函数强制要求指定一个线程参数。线程参数有 3 种：
  - `Dispatchers.Default`：计算密集型任务时，开启过高的并发反而可能会影响任务的运行效率，此时可以使用此线程参数
  - `Dispatchers.IO`：使用一种较高并发的线程策略，当要执行的代码多数时间是在阻塞和等待中，比如网络请求时，为了能够支持更高的并发数量，可以使用此线程参数
  - `Dispatchers.Main`：表示不会开启子线程，在 Android 主线程中执行代码
- `suspendCoroutine` 函数必须在协程作用域或挂起函数中才能调用。它接收一个 Lambda 表达式参数，主要作用是将当前协程立即挂起，然后在一个普通的线程中执行 Lambda 表达式中的代码。

实际项目中协程的管理比较常用的写法：
```
val job = Job()
val scope = CoroutineScope(job)
scope.launch {
    // 处理具体的逻辑
}
job.cancel()
```
