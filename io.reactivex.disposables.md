ActionDisposable:当Disposable被disposed的时候，执行Action.run()一次
> (Disposable by wrapping a Action that is executed exactly once when the Disposable is disposed)

CompositeDisposable:disposable容器，可以持有多个disposable，提供时间复杂度为O(1)的添加/删除操作

FutureDisposavle:当Disposable被disposed的时候，执行Futrue.cancel()一次

ReferenceDisposable:ActionDisposavle/RunnableDisposable/SubscriptionDisposable的父类

RunnableDisposable:当Disposable被disposed的时候，执行Runnable.cancel()一次

SerialDisposable:TBD

SubscriptionDisposable:
