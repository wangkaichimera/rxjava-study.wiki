ActionDisposable:当Disposable被disposed的时候，执行Action.run()一次
> (Disposable by wrapping a Action that is executed exactly once when the Disposable is disposed)

CompositeDisposable:disposable容器，可以持有多个disposable，提供时间复杂度为O(1)的添加/删除操作

FutureDisposable:当Disposable被disposed的时候，执行Futrue.cancel()一次

ReferenceDisposable:ActionDisposavle/RunnableDisposable/SubscriptionDisposable的父类

RunnableDisposable:当Disposable被disposed的时候，执行Runnable.cancel()一次

SerialDisposable:Disposable的容器，可以原子更新包含的Disposable为另一个。再更新的时候disposing之前的那个（Disposable），并且在自身被disposed时，处理disposition(). 
> A Disposable container that allows atomically updating/replacing the contained Disposable with another Disposable, disposing the old one when updating plus handling the disposition when the container itself is disposed.

SubscriptionDisposable:A Disposable container that handles a Subscription
