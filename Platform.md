# 平台内核与适配

Klib 以嵌入并重定位的 Java 库使用，不需要安装独立的公共前置插件。
平台内核管理资源和生命周期；适配模块负责与宿主交互。一次构建只选择需要的宿主。

## 依赖结构

| 制品 | 职责 | 宿主依赖 |
| --- | --- | --- |
| klib-platform | Scope、Disposable、KLogger、配置契约、后台任务、随机工具 | 无 |
| klib-platform-bukkit | KPlugin、Bukkit 事件、命令契约、组件、tick 与主线程调度 | Bukkit，compileOnly |
| klib-core | Bukkit/Paper 的接入入口，传递依赖 Bukkit 适配 | Bukkit |
| klib-platform-velocity | VelocityPlatform、原生命令/事件、后台调度、消息路由 | Velocity，compileOnly |
| klib-config | YAML 映射、校验、迁移与监听 | 无 |
| klib-data 及其提供器 | KV、事务、玩家缓存与存储后端 | 无；驱动按后端选择 |
| klib-lang-core | 语言文件、占位符、格式化、消息管线 | 无 |
| klib-lang | Bukkit 语言入口与路由器 | Bukkit |

`klib-command`、`klib-ui`、`klib-item`、`KComponent` 等属于游戏服能力。Velocity 使用原生
`SimpleCommand` / `BrigadierCommand` 与 `@Subscribe`，并交给 VelocityPlatform 管理注册生命周期。
此处不提供对 Bukkit 命令注解、菜单、世界、背包的代理模拟，也不宣称支持 Folia。

公共 Java 制品保持 Java 8 字节码；宿主要求的 Java 版本仍需满足。Velocity 适配的宿主 API
通过单独的编译 classpath 选择匹配的 Java 变体，不把代理 API 打进发布制品。

## 公共作用域

```java
import me.kzheart.klib.scope.Scope;
import me.kzheart.klib.scope.ScopeImpl;

Scope root = ScopeImpl.create("service", scope -> {
    scope.install(() -> closeExternalResource());
    scope.scope("feature", child -> {
        // child.install(...)：关闭 feature 时逆序释放。
    });
});
root.close();
```

Scope 的能力、子作用域、重建和逆序清理语义两端共用。初始化失败会释放已安装资源。
业务数据不由作用域自动持久化；关闭前的刷新、失败恢复由相应存储模块与业务负责。

## Bukkit 与 Paper

继续通过 `klib-core` 使用 KPlugin，在无参 `setup()` 中使用 `commands()`、`configs()`、
`events()`、`tasks()`、`components()`。Bukkit 适配同样可用于 Paper；当前没有需要独立
Paper 制品的专属实现。

需要操作独立 Scope 的高级场景，显式使用平台入口：

```java
import me.kzheart.klib.platform.bukkit.BukkitScope;

BukkitScope.of(scope).sync(() -> updatePlayer());
BukkitScope.of(scope).on(PlayerJoinEvent.class, event -> handleJoin(event.getPlayer()));
```

公共 Scope 不包含 Bukkit 事件、命令或主线程方法。旧的高级调用需要调整并重新编译；
不应把多个不同版本的未重定位 Klib 类放在同一 classpath。

## Velocity

依赖独立选择，不使用只生成 Bukkit 插件声明的 Gradle 配置：

```kotlin
dependencies {
    implementation("me.kzheart.klib:klib-platform-velocity:<klib-version>")
    implementation("me.kzheart.klib:klib-config:<klib-version>")
    compileOnly("com.velocitypowered:velocity-api:<velocity-api-version>")
}
```

主类使用 Velocity 自己的依赖注入和初始化/关闭事件。在 `ProxyInitializeEvent` 中创建运行环境，
在 `ProxyShutdownEvent` 中关闭：

```java
platform = VelocityPlatform.start(this, proxyServer, dataDirectory, klibLogger, runtime -> {
    ConfigModule.install(runtime);
    Settings settings = runtime.configs().load(Settings.class, "config.yml").value();
    runtime.listen(new ConnectionListener(settings));
    runtime.command("status", new StatusCommand(settings));
});

// ProxyShutdownEvent:
if (platform != null) platform.close();
```

`klibLogger` 是包装宿主日志的 KLogger；`dataDirectory` 使用宿主注入的插件目录。
`runtime.command` 会拒绝覆盖已注册的同名命令。原生命令自身负责权限检查、参数解析和补全。
声明监听器和命令的对象可以通过 `listen(childScope, ...)`、`command(childScope, ...)`
绑定到某个功能子作用域。初始化失败时已注册项按逆序注销。

跨服玩家路由、封禁、礼包等业务由插件实现，平台适配不持有这些规则。

## 调度与回调

- `AsyncScheduler` 按 Duration 调度后台任务，支持立即、延迟、周期执行。它不承诺主线程、tick 或区域线程。
- KPlugin 提供后台执行器；VelocityPlatform 适配代理原生调度器。
- 调用时显式传入资源所属的 Scope；作用域关闭后取消尚未运行的任务。已经执行的回调不会被强制中断。
- 周期任务抛出异常后停止；单次任务完成后从作用域移除，避免长期积累任务引用。
- Bukkit 世界/玩家操作通过 `tasks().sync(...)` 或 BukkitScope 投递到主线程。
- Velocity 没有对应的主线程能力，不提供虚假的 `sync()`。

```java
AsyncScheduler scheduler = scope.requireCapability(AsyncScheduler.class);
scheduler.after(scope, Duration.ofSeconds(5), () -> performBackgroundWork());
```

配置变更监听器通过 `CallbackExecutor` 选择执行上下文。KPlugin 投递到 Bukkit 主线程；
VelocityPlatform 使用代理后台调度；独立 Scope 未安装该能力时使用调用线程。
配置读取/解析仍发生在调用线程，不能把监听器的调度误认为异步文件读取。

## 消息

```java
VelocityMessageRouter router = scope.install(new VelocityMessageRouter(
        scope, scope.requireCapability(AsyncScheduler.class)));
LangRuntime lang = LanguageModule.install(scope, dataDirectory, classLoader, "zh_CN", null, router);
lang.send(MessageRecipient.of(source, source instanceof ConsoleCommandSource), "common.ready");
```

消息目录、变量展开与富文本管线由 lang-core 提供。Velocity 路由支持聊天、动作栏、标题和
三秒 BossBar，支持文本悬停和点击动作；物品/实体悬停当前会显式拒绝。

## 打包

Klib 与私有依赖按插件命名空间重定位；不打包宿主 API。Velocity 使用宿主 Adventure，
从最终 JAR 排除 `net.kyori` 的运行时依赖，且不能重定位适配器与宿主交互的 Adventure 类型。
Bukkit 端沿用对应的打包配置。共享文件缓存与运行时类共享是不同概念，不依赖其他插件提供 Klib。

`checkPlatformBoundary` 检查公共模块的传递依赖与 class 文件引用，并检查 Velocity 运行时图没有
Bukkit core。生命周期测试和构建检查不替代目标宿主上的实际启动验证。
