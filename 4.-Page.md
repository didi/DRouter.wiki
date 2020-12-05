## RouterPageSingle

### 典型应用场景

- Fragment容器中只同时存在一个Fragment实例
-  不耦合的前提下对Fragment进行切换和控制

### 定义Fragment

```java
@Router(path = "/fragment/first/1")
public class MessageFragment extends Fragment {
}
```

### 绑定Fragment容器

```java
RouterPageSingle pageRouter = 
    new RouterPageSingle(getSupportFragmentManager(), containerId);

// 注册监听，使得调用方可以控制
// 如果不绑定生命周期，需要手动解监听
DRouter.register(
        ServiceKey.build(IPageRouter.class)
            .setAlias("router_page_single")
            .setLifecycleOwner(this),
        pageRouter);
```

### 调用方

```java
// 使用正常的ServiceLoader方式获取
IPageRouter pageRouter = DRouter.build(IPageRouter.class)
    .setAlias("router_page_single")
    .getService();

// 注册观察者
pageRouter.addPageObserver(new IPageRouter.IPageObserver() {
    @Override
    public void onPageChange(@NonNull IPageBean from, @NonNull IPageBean to) {
    
    }
}, this);

// 切换页面，可以实现自己的IPageBean
router.showPage(new IPageBean.DefPageBean("/fragment/first/3"));
router.popPage();
```

## RouterPageStack

### 典型应用场景

- Fragment容器中以堆栈的形式存在多个Fragment实例
-  不耦合的前提下对Fragment进行切换和控制
-  使用方式基本类似RouterPageSingle

### 绑定Fragment容器

```java
RouterPageStack pageRouter = 
        new RouterPageStack(getSupportFragmentManager(), containerId);
```

## RouterPageViewPager

### 典型应用场景

- 使用ViewPager承载Fragment
-  不耦合的前提下对Fragment进行切换和控制
-  使用方式基本类似RouterPageSingle

### 绑定Fragment容器

```java
RouterPageViewPager pageRouter = 
    new RouterPageViewPager(getSupportFragmentManager(), viewPager);
// 添加数据
pageRouter.update(
        new IPageBean.DefPageBean("/fragment/first/1"),
        new IPageBean.DefPageBean("/fragment/first/2"),
        new IPageBean.DefPageBean("/fragment/first/3"));
```