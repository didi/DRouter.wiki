## DRouter

Android路由框架，基于平台化解耦的思想，服务于组件化间通信

**"版本待jcenter审核"**

## 接入方式

### 添加依赖

1.根目录下的build.gradle下添加插件依赖

```groovy
buildscript {
    dependencies {
        classpath "com.didi.drouter:drouter-plugin-proxy:xxx"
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
    compile "com.didi.drouter:drouter-api:xxx"
}
```

### 初始化，加载路由表

```java
DRouter.init(application);
```

1. 在Application中初始化，子线程加载路由表，可以重复执行，有保护
2. 如果只在主进程中使用，可以省略，内部会自动执行
3. 如果有在子进程中应用，必须在该子进程的Application中手动初始化