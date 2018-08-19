# 一、简介
XYReactDataBoard是一款比较成熟的基于RAC的响应式编程组件，它主要用来实现任意模块之间的数据通讯，它可以替代原生的Notification、KVO，delegate、NSUserdefault等数值传递方式。因为它除了可以实时传递数据，比起Notification、KVO等，实现相同的功能，XYReactDataBoard只需较少的代码，而且几乎无需关心Notification和KVO带来的手动释放、内存泄漏等问题。使用它，可以很好地提高我们的业务开发效率。目前已经在VivaVideo家族产品中得到广泛使用；

# 二、接入说明

XYReactDataBoard有两种数据板，分别是数据白板类XYReactWhiteBoard和数据黑板类XYReactBlackBoard，它们实现原理一致，但是用在不同的业务场景，下面分别进行介绍。
## 1、数据白板类：XYReactWhiteBoard
XYReactWhiteBoard是一个严格的单例，app全局只有一份，推荐在app启动初始化时进行实例化。因为是单例，所以它可以实现内存中任意模块之间的数据实时通讯，具体使用例子如下：
   1）数据的订阅（必须），首先你需要针对某一个key值进行订阅，代码如下：

   ```Objective-C
     [[[XYReactWhiteBoard shareBoard] signalForKey:@"video_edit_key"] subscribeNext:^(id x) {
          NSLog(@"----------------->%@",x);
      }]; 

或者

   `id x =  [[[XYReactWhiteBoard shareBoard] valueForKey:@"video_edit_key"]];`

