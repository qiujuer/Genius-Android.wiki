## 功能模块

* `command`
  > *  独立服务进程执行命令行工作
  > *  与`ProcessBuilder`操作类似
  > *  智能修正运行错误，解决运行故障
  > *  一键化的启动与取消操作，自由控制
  > *  可同步与异步方式执行，可回调事件

* `net `
  > *  一键`Ping` `DNS` `TelNet` `TraceRoute`
  > *  可控制，可取消；不必关心细节问题
  > *  并发的路由任务，可在40s左右测试完成

* `util`
  > *  `HashKit`  字符串与文件`MD5`获取
  > *  `Tools` `ID` `SN` 确定设备唯一标识
  > *  `Log` 如系统Log一样使用简单，一键开关
  > *  `Log` 可存储日志到文件，方便分析差错
  > *  `Log` 可添加事件监听，方便界面显示日志信息
  > *  `FixedList` 定长队列，自动弹出，保持队列数量
  > *  `UIKit` 操作Ui线程，比如从子线程切换到主线程工作
 > *  `GeniusException` 自定义异常类，可截获异常，做自定义处理



## 获取库

* `Star` 和 `Fork` 项目。
* `MavenCentral` 远程导入 :

```gradle
// 在项目 "build.gradle" 中添加
dependencies {
  compile 'com.github.qiujuer:genius-kit:3.0.0-SNAPSHOT'
}

```
## 更新日志

* 版本：`3.0.0`
* 日期：`2015-03-07`
* 日志：[`更新日志`](NotesThird)

## 使用方法

##### 初始化与销毁

```java
GeniusKit.initialize(Application application);
GeniusKit.dispose();

```
##### `command` 模块

##### `net` 模块

##### `util` 模块
