ConnectableObservable:在调用connect()方法以前不会开启发送数据（等全部有意关注的Observer订阅以后再发送数据）。>
> ObservableAutoConnect：继承自ConnectableObservable，注册的Observer到了指定数目，自动connect
> ObservableRefCount:TBD
> ObservableRepay.Replay
