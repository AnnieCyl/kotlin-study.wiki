# Kotlin 学习笔记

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

