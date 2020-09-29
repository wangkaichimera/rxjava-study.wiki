[ioreactivex官网](http://reactivex.io/)

https://github.com/ReactiveX/RxJava/wiki/Transforming-Observables

Completable:[Completable.java(V2)](https://github.com/ReactiveX/RxJava/blob/2.x/src/main/java/io/reactivex/Completable.java)
> 延迟计算，不关心返回值，就像一个只发出onComplete和onError的Observable.

Flowable:[Flowable.java(V2)](https://github.com/ReactiveX/RxJava/blob/2.x/src/main/java/io/reactivex/Flowable.java)
> 实现了reactive stream协议,支持背压

Maybe:[Maybe.java(V2)](https://github.com/ReactiveX/RxJava/blob/2.x/src/main/java/io/reactivex/Maybe.java)
> 延迟计算，单个发射值，无（发射）值或异常
> 发射值（onSuccess）以后，onError不会被调用

Observable:[Observable.java(V2)](https://github.com/ReactiveX/RxJava/blob/2.x/src/main/java/io/reactivex/Observable.java)
> 不支持背压，可选的，多值的基本的reactive接口提供了工厂方法，中间操作符（方法），能消费同步/异步reactive数据流

Single:[Single.java(V2)](https://github.com/ReactiveX/RxJava/blob/2.x/src/main/java/io/reactivex/Single.java)
> 只发射单一一个成功值或者异常，没有onComplete


[Source](https://www.cnblogs.com/toUpdating/p/9551247.html)

RxJava 2 features several base classes you can discover operators on:

io.reactivex.Flowable: 0..N flows, supporting Reactive-Streams and backpressure

io.reactivex.Observable: 0..N flows, no backpressure,

io.reactivex.Single: a flow of exactly 1 item or an error,

io.reactivex.Completable: a flow without items but only a completion or error signal,

io.reactivex.Maybe: a flow with no items, exactly one item or an error.