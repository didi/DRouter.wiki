## DRouter

Android路由框架，基于平台化解耦的思想，服务于组件化间通信

### 主流框架间对比

特性 | ARouter |  WMRouter | DRouter
|  :-- | :--  | :--  | :--  |
路由注册 | 注解处理器 | 注解处理器+插件写文件 | 扫描全部类
加载路由表 | 运行时扫描dex<br>性能损耗大 | 运行时读文件<br>性能损耗中 | 运行时new已知类<br>性能较好
子线程初始化 | 不支持 | 支持 | 支持
注解正则表达式 | 不支持 | 支持 | 支持
Activity指定拦截器 | 不支持 | 支持 | 支持
导航到View | 不支持 | 不支持 | 支持
Fragment路由 | 不支持 | 不支持 | 支持
回调式onActivityResult | 不支持 | 不支持 | 支持
路由异步完成 | 不支持 | 不支持 | 支持
Service指定构造器 | 不支持 | 复杂 | 简单
Service多维过滤器 | 不支持 | 不支持 | 支持
高性能跨进程 | 不支持 | 不支持 | 支持
VirtualApk | 不支持 | 不支持 | 支持
Dependence | 2个lib+(1个plugin) | 2个lib+1个plugin | 1个lib+1个plugin
自升级插件 | 不支持 | 不支持 | 支持

## 接入方式

### 添加依赖

1.根目录下的build.gradle下添加插件依赖

```groovy
buildscript {
    dependencies {
        classpath "com.didi.drouter:drouter-plugin-proxy:1.0.0"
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
    api "com.didi.drouter:drouter-api:1.0.3"
}
```
4.无需添加混淆规则

### 初始化，加载路由表

```java
DRouter.init(application);
```

1. 在Application中初始化，子线程加载路由表，可以重复执行，有保护
2. 如果只在主进程中使用，可以省略，内部会自动执行
3. 如果有在子进程中应用，必须在该子进程的Application中手动初始化