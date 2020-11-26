## FragmentPage

### 典型应用场景

- 不耦合的情况下对页面进行导航
- 使用Router去加载Fragment
- Fragment容器中只同时存在一个Fragment实例

### 定义Fragment

```java
@Router(path = "/fragment/first/1")
public class MessageFragment extends Fragment {
}
```

### 主体部分

```java
RouterPageSingle pageRouter = 
    new RouterPageSingle(getSupportFragmentManager(), containerId);

// 动态注册Service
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
```

> 使用方式同PageSingle类似

- Fragment容器中可以存在多个Fragment实例

> 差异

1.创建主体部分

```java
RouterPageStack pageRouter = 
        new RouterPageStack(getSupportFragmentManager(), containerId);
```



> 使用方式同PageSingle类似

- 使用ViewPager承载Fragment

> 差异

1.创建主体部分

```java
RouterPageViewPager pageRouter = 
    new RouterPageViewPager(getSupportFragmentManager(), viewPager);
```

2.主体更新数据源

```java
pageRouter.update(
        new IPageBean.DefPageBean("/fragment/first/1"),
        new IPageBean.DefPageBean("/fragment/first/2"),
        new IPageBean.DefPageBean("/fragment/first/3"),
        new IPageBean.DefPageBean("/fragment/first/4"),
        new IPageBean.DefPageBean("/fragment/first/5"),
        new IPageBean.DefPageBean("/fragment/first/6"));
```