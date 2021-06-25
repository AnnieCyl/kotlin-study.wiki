# Android 学习笔记

## 广播
Android 中广播分为：
- 标准广播：完全异步执行的广播，所有的接收者几乎同一时刻收到广播，没有先后顺序，此种广播不可被截断。
- 有序广播：同步执行的广播，同一时刻只能有一个接收者能够收到这条广播，这个接收者处理完以后广播才会继续传递。优先级高的接收者可以截断广播，这样后面的接收者就无法收到广播了。

注册广播：
- 动态注册：在代码中注册。动态注册的 BroadcastReceiver 一定要取消注册才行。
- 静态注册：在 AndroidManifest.xml 中注册

隐式广播：没有具体指定发送给哪个应用程序的广播，大多数系统广播属于隐式广播。在 Android 8.0 系统后，所有的隐式广播都不允许使用静态注册的方式来接收了，只要少数特殊的系统广播目前仍然允许使用静态注册的方式来接收。

## 持久化
### 文件存储
`Context.openFileOutput()` 方法可以用于将数据存储到指定的文件中：
* 第一个参数：文件名（不包含路径），所有文件默认存到 `/data/data/<pakage name>/files/` 目录下
* 第二个参数：文件操作模式
  * MODE_PRIVATE：当指定相同文件名时，所写入的内容会覆盖原文件中的内容
  * MODE_APPEND：如果文件已存在，就往文件追加内容，不存在就创建新文件

`Context.openFileInput()` 方法用于从文件中读取数据

### SharedPreferences
SharedPreferences 文件都是存放在 `/data/data/<pakcage name>/shared_prefs/` 目录下。

Context 类的 `getSharedPreferences()` 方法接收两个参数：
* 第一个参数：SharedPreferences 文件名称
* 第二个参数：操作模式，目前只有 `MODE_PRIVATE`，表示只有当前的应用程序才可以对这个 SharedPreferences 文件进行读写。

Activity 类的 `getPreferences()` 方法只接收一个参数：操作模式。因为这个方法自动将当前 Activity 的类名作为 SharedPreferences 的文件名。

### SQLite 数据库

SQLiteOpenHelper 是一个抽象类，需要我们创建一个自己的帮助类去继承它。

数据库文件会存放在 `/data/data/<package name>/databases/` 目录下

### ContentProvider

ContentProvider 的用法一般有两种：
* 使用现有的 ContentProvider 读取和操作相应程序中的数据
* 创建自己的 ContentProvider，给程序的数据提供外部访问接口

## 多媒体
### 通知
通知渠道：每条通知都要属于一个对应的渠道

Intent 倾向于立即执行某个动作，而 PendingIntent 倾向于在某个合适的时机执行某个动作，所以也可以把 PendingIntent 简单地理解为延迟执行的 Intent。 

开发者只能在创建通知渠道的时候为它指定初始的重要等级，通知渠道一旦创建就不能再通过代码修改了。

应用关联缓存目录：SD 卡中专门用于存放当前应用缓存数据的位置，调用 getExternalCacheDir() 方法获取这个目录，路径是 /sdcard/Android/data/<package name>/cache

## Service
前台 Service：前台 Service 和普通 Service 最大的区别是，它一直会有一个正在运行的图标在系统的状态栏显示，一直保持运行状态。调用 `startForeground()` 方法以后会让 Service 变成一个前台 Service。

IntentService 可以在服务执行完了以后自动停止服务

## Bitmap

Bitmap 转 buffer 数据有以下三种方式：
- Bitmap 转成 png 压缩格式 buffer
- Bitmap 转成 RGBA 数据
- Bitmap 转成 RGB 数据

### Bitmap 转成 png 压缩格式 buffer
```
ByteArrayOutputStream baos = new ByteArrayOutputStream();
bitmap.compress(Bitmap.CompressFormat.PNG, 100, baos);
```
这种方式 compress 比较耗时，调用一次需要 140ms 左右

### Bitmap 转成 RGBA 数据
```
int size = bitmap.getByteCount();
ByteBuffer buf = ByteBuffer.allocate(size);
bitmap.copyPixelsToBuffer(buf);
byte[] rgba = buf.array();
```
这种方式转成 buffer 耗时比较少，只需要 8ms 左右

### Bitmap 转成 RGB 数据
```
// 先转成 RGBA
int size = bitmap.getByteCount();
ByteBuffer buf = ByteBuffer.allocate(size);
bitmap.copyPixelsToBuffer(buf);
byte[] rgba = buf.array();

// 从 RGBA 转 RGB
byte[] pixels = new byte[(rgba.length / 4) * 3];
int count = rgba.length / 4;
for (int i = 0; i < count; i++) {
    pixels[i * 3] = rgba[i * 4];        //R
    pixels[i * 3 + 1] = rgba[i * 4 + 1];    //G
    pixels[i * 3 + 2] = rgba[i * 4 + 2];       //B
}

return pixels;
```
