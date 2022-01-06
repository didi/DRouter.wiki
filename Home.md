## DRouter

Android路由框架，基于平台化解耦的思想，服务于组件化间通信

### 主流框架间对比

特性 | ARouter |  WMRouter | DRouter
|  :-- | :--  | :--  | :--  |
依赖 | 2个lib+(1个plugin) | 2个lib+1个plugin | 1个lib+1个plugin
路由注册 | 注解处理器 | 注解处理器+插件写文件 | 扫描全部类
加载路由表 | 运行时扫描dex<br>反射实例类<br>性能损耗大 | 运行时读文件<br>反射实例类<br>性能损耗中 | 运行时new路由类<br>无反射<br>性能较好
子线程初始化 | ❌ | ✅  | ✅ 
注解正则表达式 | ❌ | ✅  | ✅ 
Activity指定拦截器 | ❌ | ✅ | ✅ 
导航到View | ❌ | ❌ | ✅ 
Fragment路由 | ❌ | ❌ | ✅ 
回调式onActivityResult | ❌ | ❌ | ✅ 
路由异步完成 | ❌ | ❌ | ✅ 
Service指定构造器 | ❌ | ⚠️| ✅ 
Service多维过滤器 | ❌ | ❌ | ✅ 
高性能跨进程 | ❌ | ❌ | ✅ 
VirtualApk | ❌ | ❌ | ✅ 
自升级插件 | ❌ | ❌ | ✅ 
共享内存(完善中) | ❌ | ❌ | ✅ 

⚠️表示虽然支持，但是使用繁琐复杂

## 接入方式

### 添加依赖

1.根目录下的build.gradle下添加插件依赖

```groovy
buildscript {
    dependencies {
        classpath "io.github.didi:drouter-plugin-proxy:1.0.2"
    }
}
```

2.在application module中应用插件

```groovy
apply plugin: 'com.android.application'
apply plugin: 'com.didi.drouter'
```

3.添加Java代码依赖

```groovy
dependencies {
    api "io.github.didi:drouter-api:2.2.1"
}
```
4.无需添加混淆规则

### 初始化，加载路由表

```java
DRouter.init(application);
```

1. 在Application中初始化，可重复执行，有保护
2. 如果只在主进程中使用，可以省略，内部会自动执行
3. 如果有在子进程中应用，必须在该子进程的Application中手动初始化