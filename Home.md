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