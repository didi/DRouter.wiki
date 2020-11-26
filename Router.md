## Activity导航

### 典型应用场景

- 不方便直接拿到Activity.class
- 端外、push、h5通过URI跳转Activity页面
- 回调式onActivityResult，无需在Activity中覆写方法接收结果

### 定义和注册

- scheme和host都是可省的，如果仅限于app内跳转，建议只用path
- scheme、host、path都支持正则表达式，需要匹配任意字符串，可以使用".*"
- path如果不是正则表达式，必须以/开头

```java
@Router(scheme = "didi", host = "router", path = "/login")
public class ActivityLogin extends Activity {
}
```

### 发起导航

- putExtra的参数会存放到Activity的Intent中
- putAddition的参数无法传递到Intent
- 更多扩展能力参考Extend类，导航时使用putExtra(key, value)扩展

```java
DRouter.build("didi://router/login")
       .putExtra(key, value)
       .start(context, new RouterCallback() {
            @Override
            public void onResult(@NonNull Result result) {
                boolean r = result.isActivityStarted();
            }
       });
```

### 回调式onActivityResult

- Activity内部正常setResult后，可以直接拿到返回的result
- 省略覆写Activity的onActivityResult方法和requestCode定义

```java
DRouter.build("didi://router/login")
       .putExtra(key, value)
       .start(this, new RouterCallback.ActivityCallback() {
            @Override
            public void onActivityResult(int resultCode, Intent data) {
            }
       });
```

- 如果不方便添加注解，可以使用原生intent方式打开Activity，同样支持回调式onActivityResult

```java
DRouter.build(null)
       .putExtra(Extend.START_ACTIVITY_VIA_INTENT, intent)
       .putExtra(key, value)
       .start(this, new RouterCallback.ActivityCallback() {
            @Override
            public void onActivityResult(int resultCode, Intent data) {
            }
       });
```

### 端外跳转

- 提供一个端外跳转的入口Activity，通过DRouter分发出去，然后关闭页面

```java
<activity android:name=".SchemeActivity">
    <intent-filter>
        <data android:scheme="didi" />
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.BROWSABLE" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```
```java
// 自定义入口Activity
public class SchemeActivity extends Activity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        DRouter.build(getIntent().getData()).start(this);
        finish();
    }
}
```

## Fragment导航

### 典型应用场景

- 获取Fragment实例或者Class

### 定义和注册

- scheme、host、path命名策略同Activity

```java
@Router(scheme = "didi", host = "router", path = "/message")
public class MessageFragment extends Fragment {
}
```

### 发起导航

- putExtra的参数会存放到Fragment的setArguments中
- putAddition的参数无法传递到Fragment
- putExtra(Extend.START_FRAGMENT_NEW_INSTANCE,false)，可以关闭自动实例化

```java
DRouter.build("didi://router/message")
       .putExtra(key, value)
       .start(context, new RouterCallback() {
            @Override
            public void onResult(@NonNull Result result) {
                   Fragment f = result.getFragment();
                   Class<?> fCls = result.getRouterClass();
            }
       });
```

## View导航

### 典型应用场景

- 获取View实例或者Class

### 定义和注册

- scheme、host、path命名策略同Activity

```java
@Router(scheme = "didi", host = "router", path = "/view/circle")
public class CircleView extends View {
}
```

### 发起导航

- putExtra的参数会存放到View的setTag中
- putAddition的参数无法传递到View
- putExtra(Extend.START_VIEW_NEW_INSTANCE,false)，可以关闭自动实例化

```java
DRouter.build("didi://router/view/circle")
       .putExtra(key, value)
       .start(context, new RouterCallback() {
            @Override
            public void onResult(@NonNull Result result) {
                   View v = result.getView();
                   Class<?> vCls = result.getRouterClass();
            }
       });
```

## RouterHandler导航

### 典型应用场景

- 端外、push、h5跳转到native代码
- 无需下沉接口的组件间通信，有数据返回能力
- 增强版EventBus

### 静态定义和注册

- 每次调用都会实例化
- scheme、host、path命名策略同Activity

```java
@Router(scheme = "didi", host = "router", path = "/sendOrder",
        thread = Thread.WORKER)   //指定执行线程
public class SendOrderHandler implements IRouterHandler {
    @Override
    void handle(@NonNull Request request, @NonNull Result result);
        // result可以添加数据，会返回给调用方
    }
}
```

### 动态定义和注册

- 在内部注册一个监听者，不会重新实例化，类似EventBus，比EventBus增加了数据返回的能力
- 如果注册时使用了lifecycleOwner，会自动解注册

```java
// 动态注册
IRegister register = 
       DRouter.register(
              RouterKey.build("/dynamic/handler").setLifecycleOwner(lifecycleOwner), 
              new IRouterHandler() {
                     @Override
                     public void handle(@NonNull Request request, @NonNull Result result) {
                     }
              });
// 解注册，如果注册时使用了生命周期，则可省
register.unregister();
```

### 发起导航

```java
DRouter.build("didi://router/sendOrder")
       .putExtra(key, value)
       .start(context, new RouterCallback() {
            @Override
            public void onResult(@NonNull Result result) {
            }
       });
```

## HoldResult扩展

> 正常情况下Activity被start后以及RouterHandler的handle方法执行完成后，RouterCallback中的Result会立刻返回，如果希望RouterCallback中的Result可以等待目标某个触发时机然后才返回Result，同时不阻塞当前线程，可以考虑暂存Result

### 典型应用场景

- 启动登录页，等待用户真正登陆成功后回调
- 用户端外冷启动App，需要等待MainActivity的onResume回调或某些事情准备好后再回调
- RouterHandler有耗时任务，希望等待执行完后再返回给调用方，又不阻塞调用方

### 配置

- Activity和RouterHandler增加hold参数，就启用了HoldResult

### 异步Activity

```java
@Router(scheme = "didi", host = "router", path = "/login"
        hold = "true")
public class ActivityLogin extends Activity {

    @Override
    protected void onCreate() {
        super.onCreate();
        Request request = RouterHelper.getRequest(this);
        Result request = RouterHelper.getResult(this);

        // 根据业务，在某个时间点触发这个释放(必须有)
        RouterHelper.release(this);
    }
}
```

### 异步RouterHandler

```java
@Router(scheme = "didi", host = "router", path = "/sendOrder",
        hold = "true")
public class SendOrderHandler implements IRouterHandler {
    @Override
    void handle(@NonNull Request request, @NonNull Result result);
        
        // 根据业务，在某个时间点触发这个释放(必须有)
        RouterHelper.release(request);
    }
}
```

### 发起导航

- 同普通的导航方式一样

```java
DRouter.build("didi://router/sendOrder")
       .setHoldTimeout(3000)         // 设置超时时间内未返回则自动回调callback
       .start(context, new RouterCallback() {
            @Override
            public void onResult(@NonNull Result result) {
                // 只有目标被释放后才会回调，且不会阻塞该线程
            }
       });
```

## 拦截器

### 典型应用场景

- 目标页面需要某种权限，比如登陆
- 目标页面需要先进行某项操作，比如打开定位功能
- 注意：只有当目标存在时，拦截器才会执行

### 定义拦截器

- 全局拦截器是指任意请求都会执行

```java
@Interceptor(priority = 1,                   //可选，优先级，值越大优先级越高
             global = true)                  //可选，是否是全局拦截器
public class LoginInterceptor implements IRouterInterceptor {
    @Override
    public void handle(@NonNull Request request) {

        if (isGo?) {
            request.getInterceptor().onContinue();
        } else {
            request.getInterceptor().onInterrupt();
        }
    }
}
```

### 应用

```java
@Router(path = "/main",
        interceptor = LoginInterceptor.class)
public class MainActvity extends Activity {
}
```
