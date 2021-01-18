# How do I use RxBus?
* **注册**

我们通常在activity的onCreate()方法中进行注册。
```
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        RxBus.get().register(this);
    }
```
* **注销**

我们通常在activity的onDestroy()方法中进行注销。
```
    @Override
    protected void onDestroy() {
        RxBus.get().unregister(this);
        super.onDestroy();
    }
```
* **发送事件**
```
RxBus.get().post(new RxBusEvent());
```
* **接收事件**
```
    @Subscribe(threadMode = ThreadMode.NEW_THREAD)
    public void onRxBusEvent(RxBusEvent rxBusEvent) {
        
    }
```
   
