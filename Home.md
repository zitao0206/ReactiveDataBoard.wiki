# 一、简介
ReactiveDataBoard是一款的基于RAC的响应式编程组件，它主要用来实现任意模块之间的数据通讯，它可以替代原生的Notification、KVO，delegate、NSUserdefault等数值传递方式。因为它除了可以实时传递数据，比起Notification、KVO等，实现相同的功能，ReactiveDataBoard只需较少的代码，而且几乎无需关心Notification和KVO带来的手动释放、内存泄漏等问题。使用它，可以很好地提高我们的业务开发效率。目前已经在VivaVideo家族产品中得到广泛使用；

# 二、接入说明

ReactiveDataBoard有两种数据板，分别是数据白板类ReactiveWhiteBoard和数据黑板类ReactivetBlackBoard，它们实现原理基本一致，ReactiveWhiteBoard是单例，ReactivetBlackBoard需要实例化使用，下面分别进行介绍。
## 1、数据白板类：XYReactWhiteBoard
XYReactWhiteBoard是一个严格的单例，app全局只有一份，推荐在app启动初始化时进行实例化。因为是单例，所以它可以实现内存中任意模块之间的数据实时通讯，具体使用例子如下：
   * 1）数据的订阅（必须），首先你需要针对某一个key值进行订阅，代码如下：

   ```
      [[RACWB addObserver:self forKey:@"rac_test_key"] subscribeNext:^(id  _Nullable x) {
        NSLog(@"RACMainViewController----->%@",x);
       }];
或者
    id x =  [[RACWB valueForKey:@"rac_test_key"]];
   ```
  * 2）数据的发送（必须），然后你需要对指定的key值进行设置，代码如下：

   ```
    [RACWB setValue:@"hello world.." forKey:@"video_edit_key"]; 
   ```

 *  3）key值数据的移除（可选，但是强烈推荐）， 如果你已经完成你的数据传递，建议针对key值进行remove，代码如下：

   ```
   [RACWB removeObserver:@"video_edit_key"];
   ```
当然以上的订阅者是一对多的订阅，也就是说，1）中的订阅者代码，可以在多处编写，订阅者之间相互独立，它们都会被执行，类似Notification。但是比起Notification，它更加灵活与更多功能，因为它享受到了RACSignal带来的种种福利，它还具有信号的暂停与重启功能，方法如下：

``` 
- (void)pauseSignalForKey:(NSString *_Nullable)key;
- (void)restartSignalForKey:(NSString *_Nonnull)key;
```


#二、实现原理
ReactiveWhiteBoard的实现原理不是很复杂，数据黑板和数据白板的原理是一样的，只是为了适应不同的业务场景才进行区分。
## 1、ReactiveWhiteBoard的实现
ReactiveWhiteBoard内部维护了两个字典，subjects和values，分别用来存储订阅者和要传递的值对象；
* 1）订阅者代码分析：
``` 
- (RACSignal *)addObserver:(id)obj forKey:(NSString *)key
{
    if (key.length <= 0) return [RACSignal empty];
    @synchronized (self) {
       [self.flags setValue:@(ReactiveBlackBoardFlagOn) forKey:key];
       NSString *insideKey = [NSString stringWithFormat:@"%@_%@_%p",key,NSStringFromClass([obj class]),obj];
       RACSubject *subject = [RACSubject subject];
       [self.observers setValue:subject forKey:insideKey];
       return subject;
    }
}
``` 
每次订阅者代码的执行，都会根据key值以及对象方法名字，内存地址，生成唯一的RACSubject，RACSubject是一个热信号，它可以有多个订阅者，
所以每个key值可以有多个订阅者，详见：
《FRP与RAC介绍（一）》：https://blog.csdn.net/lizitao/article/details/78721650


* 2）信号发送者代码分析：
这个就比较简单了，如下：
``` 
- (void)setValue:(id)value forKey:(NSString *)key
{
    if (key.length <= 0) return;
    @synchronized (self.values) {
        [self.values setValue:value forKey:key];
    }
    if (ReactiveBlackBoardFlagOn == [[self.flags valueForKey:key] integerValue]) {
        NSArray *arr = [self subjectsForKey:key];
        [arr enumerateObjectsUsingBlock:^(RACSubject *subject, NSUInteger idx, BOOL * _Nonnull stop) {
            [subject sendNext:value];
        }];
    }
}
``` 
当执行信号的发送代码时，首先它会将对应key值的value存储到self.values中，然后根据key去取对应的RACSubject，执行sendNext:操作，根据《FRP与RAC介绍（一）》文中介绍，这一步是在执行订阅者代码，并将value传递过去。
 

# 四、注意事项
* 1、能用ReactiveBlackBoard的时候，尽量优先使用ReactiveBlackBoard，简单的业务场景，通讯数据的比较小，可以用ReactiveWhiteBoard，如果业务场景较复杂，推荐ReactiveBlackBoard。
* 2、ReactiveWhiteBoard/ReactiveBlackBoard的使用，不要忘记最终的remove操作，虽然它不会带来像notificaiton和kvo等内存泄露问题，但是由于内部字典的不断增加，最终可能仍会带来内存膨胀的问题。
* 3、ReactiveWhiteBoard是全局的单例，也就意味着它的block回调会持有变量，所以如果订阅者回调里持有self，别忘记__weak __typeof(self) weakSelf = self;
* 4、ReactiveWhiteBoard是采取的观察者设计模式开发的，内部维护了热信号的数组，所以，请首先保证订阅者代码得到执行，否则将不会收到任何数据。
* 5、数据通讯的完全依赖key值，十分灵活，这就意味着key容易重复，因此可能会带来各种问题，所以使用前，请确保你key值的唯一性。
* 6、ReactiveWhiteBoard适用于普通的业务代码数据通讯，跨模块，跨组件等；ReactiveBlackBoard适合作为一个复杂对象（例如，可重复压栈的VC）的属性变量来使用，复杂的业务类建议自带了一份ReactiveBlackBoard，便于内部模块间的数据通讯。