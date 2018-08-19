# 一、简介
XYReactDataBoard是一款比较成熟的基于RAC的响应式编程组件，它主要用来实现任意模块之间的数据通讯，它可以替代原生的Notification、KVO，delegate、NSUserdefault等数值传递方式。因为它除了可以实时传递数据，比起Notification、KVO等，实现相同的功能，XYReactDataBoard只需较少的代码，而且几乎无需关心Notification和KVO带来的手动释放、内存泄漏等问题。使用它，可以很好地提高我们的业务开发效率。目前已经在VivaVideo家族产品中得到广泛使用；

# 二、接入说明

XYReactDataBoard有两种数据板，分别是数据白板类XYReactWhiteBoard和数据黑板类XYReactBlackBoard，它们实现原理一致，但是用在不同的业务场景，下面分别进行介绍。
## 1、数据白板类：XYReactWhiteBoard
XYReactWhiteBoard是一个严格的单例，app全局只有一份，推荐在app启动初始化时进行实例化。因为是单例，所以它可以实现内存中任意模块之间的数据实时通讯，具体使用例子如下：
   * 1）数据的订阅（必须），首先你需要针对某一个key值进行订阅，代码如下：

   ```Objective-C
     [[[XYReactWhiteBoard shareBoard] signalForKey:@"video_edit_key"] subscribeNext:^(id x) {
          NSLog(@"----------------->%@",x);
      }]; 
   ```
或者
   ```Objective-C
   id x =  [[[XYReactWhiteBoard shareBoard] valueForKey:@"video_edit_key"]];
   ```
    * 2）数据的发送（必须），然后你需要对指定的key值进行设置：代码如下：

```Objective-C
[[XYReactWhiteBoard shareBoard] setValue:@"hello world.." forKey:@"video_edit_key"]; 
```

    * 3) key值数据的移除（可选，但是强烈推荐）， 如果你已经完成你的数据传递，建议针对key值进行remove，代码如下：

```Objective-C
[[XYReactWhiteBoard shareBoard] removeValueForKey:@"video_edit_key"];
```
当然以上的订阅者是一对多的订阅，也就是说，1）中的订阅者代码，可以在多处编写，订阅者之间相互独立，它们都会被执行，类似Notification。XYReactWhiteBoard同时也提供一个api，用来实现数据的单独传递，这个订阅者代码只会执行一次，不可被覆盖，不可被多次订阅（多余的订阅者代码不会被执行），方法如下：

```Objective-C
- (nonnull RACSignal *)singleSignalForKey:(NSString *)key;
```

以上即完成数据的黑板传递，详细的使用注意事项，见下面具体介绍。

## 2、数据黑板类：XYReactBlackBoard
XYReactBlackBoard是一个普通的工具类，也就是说，要使用它，你首先需要初始化它，它可以作为任意类对象的内部变量去使用，多个对象之间的通讯，需要持有一份whiteBoard才行，它的使用也很简单：
   * 1）初始化（必须）：

```Objective-C
XYReactBlackBoard *blackBoard = [[XYReactBlackBoard alloc] init];
```

   * 2）数据的订阅（同whiteBoard）（必须）：
```Objective-C
[[blackBoard signalForKey:@"video_edit_key"] subscribeNext:^(id x) {
        NSLog(@"video_edit_key:--------->%@",x);
 }];
```
   * 3）数据的发送（同whiteBoard）（必须）：
```Objective-C
  [blackBoard setValue:@"test" forKey:@"video_edit_key"];
```
   * 4）信号的删除操作（可选，同whiteBoard）：
```Objective-C
 [blackBoard removeValueForKey:@"video_edit_key"];
```
   * 5） 信号的暂停与重启（可选）
```Objective-C
 [blackBoard pauseSignalForKey:@"video_edit_key"];
```

```Objective-C
 [blackBoard restartSignalForKey:@"video_edit_key"];
```
信号暂停后，针对次key值的信号将不会在接收到信号的传值；
