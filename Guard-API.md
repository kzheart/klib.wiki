# Guard API

定义 Guard 门户与受保护商品之间的生命周期边界：商品用它编译，运行时由服务器上的 `KlibGuard.jar` 提供这些类。

| 制品 | 版本 | 许可证 |
| --- | --- | --- |
| `me.kzheart.klib:klib-guard-api:<guard-api-version>` | 跟随 `KlibGuard.jar`，不跟随普通 Klib 模块或 Klib Gradle 插件 | Apache License 2.0（仓库根目录） |

- 本模块**不包含**授权协议、JNI、Native、下载器或任何生产密钥。
- Guard runtime 与 Native 在私有仓库独立维护和授权。

适用场景：

- 编写由 KlibGuard 动态加载的受保护商品；
- 继承 `KlibCloudPlugin` 使用商品级数据目录、日志和根 `Scope`；
- 通过门户 Broker 与同服 TabooLib 插件双向共享 Kether action；
- 直接实现 `RemotePluginEntrypoint` 接管完整生命周期。

普通 Bukkit/Paper 插件不需要本模块，继续使用 [Klib Gradle 插件](https://github.com/kzheart/klib-gradle-plugin)。

## 快速开始

商品必须把 Guard API 保持为 `compileOnly`，并按目标服务端声明 Bukkit/Paper API：

```kotlin
dependencies {
    compileOnly("me.kzheart.klib:klib-guard-api:<guard-api-version>")
    compileOnly("org.spigotmc:spigot-api:1.12.2-R0.1-20180712.012057-156") {
        isTransitive = false
    }
}
```

- `klib-guard-api` 传递暴露编译所需的 `klib-core` API。
- **不要把 Guard API 或 Core 打进、重定位进商品 JAR**，否则商品类与父加载器中的生命周期类型会产生不同的类身份。

```java
package com.example.cloud;

import me.kzheart.klib.guard.KlibCloudPlugin;
import me.kzheart.klib.scope.Scope;

public final class CloudExample extends KlibCloudPlugin {
    @Override
    protected void setup(Scope root) {
        logger().info("正在启用 " + host().productId());
        root.install(() -> logger().info("商品资源已释放"));
    }
}
```

商品 JAR 还必须包含 `META-INF/klib-guard/entrypoint`：

```text
com.example.cloud.CloudExample
```

- 可用 Klib Gradle 插件的 `guardProduct { entrypoint("com.example.cloud.CloudExample") }` 生成入口描述并构建商品包，见 [构建与打包](Build#guard-商品)。
- 商品包由 Guard 门户加载，**不能作为普通 Bukkit 插件部署**。
- 签名和交付规则由 Guard runtime 的私有接入文档定义。

## 主要类型

| 类型 | 用途 |
| --- | --- |
| `KlibCloudPlugin` | 推荐的商品生命周期基类，负责创建和关闭根 `Scope` |
| `RemotePluginEntrypoint` | Guard 调用的底层 load、enable、disable 契约 |
| `PluginHost` | 提供商品 ID、代次、Kether Broker、门户插件、服务端、数据目录和日志器 |
| `KetherInteropBroker` | 把已认证商品代次绑定到门户 Kether 路由 |
| `KetherInteropEndpoint` | 商品私有 Kether 运行时的句柄式解析与执行端点 |
| `KetherInteropRegistration` | 发布、撤销 action，并在商品关闭时解除整个代次 |

`KlibCloudPlugin` 的生命周期方法：

| 方法 | 用途 |
| --- | --- |
| `load()` | 读取轻量配置 |
| `setup(Scope)` | 安装监听器、任务和存储资源 |
| `disable()` | 只处理无法归入 Scope 的最后清理 |

**不要直接调用** `onLoad`、`onEnable` 或 `onDisable`。

## Guard Kether Broker

`me.kzheart.klib.guard.kether` 包只包含父加载器可见的 Java 8 ABI。商品通常不直接实现这些接口，而是用 `klib-script` 的 `GuardKetherInterop`：

```java
StatementRegistry statements = new StatementRegistry();
GuardKetherInterop interop = GuardKetherInterop.install(root, statements, host());

statements.registerShared(root, "myproduct", "hello",
        QuestActionParser.of(reader -> {
            String value = reader.nextToken();
            return new QuestAction<Object>() {
                @Override
                public CompletableFuture<Object> process(QuestContext.Frame frame) {
                    return CompletableFuture.<Object>completedFuture(value);
                }
            };
        }));
```

- 门户把 `productId + generation + namespace:action` 绑定为路由。
- `klib-script` 在 Guard 商品中应保持**商品私有并重定位**；只有 Guard API 与 Core 由门户父加载器提供。
- **不要**把 `KetherInteropEndpoint`、商品 ClassLoader 或商品身份自行注册到 Bukkit 服务中。
- Script 侧的完整用法见 [Script](Script)。

### 句柄与关闭

<details>
<summary>展开：解析句柄、外部对象适配与 Scope 关闭时的撤销顺序</summary>

- 商品的 parser、action 和 frame 不会作为返回值交给父加载器；解析只返回不透明的 `long` 句柄。
- 外部 Reader/Frame 仍按 TabooLib OpenContainer 的活对象协议反射适配，异步结果使用 JDK `CompletionStage`。
- Scope 关闭时注册会先撤销，旧代次句柄立即失败，尚未完成的 future 也会取消。

</details>

## 线程与生命周期

- API 与商品源码都保持 Java 8 语法/API。
- Bukkit 状态只能在主线程访问；异步结果必须通过 `SchedulerFactory` 或 Bukkit 调度器切回主线程。
- 商品拥有独立数据目录和根 `Scope`，关闭时资源按 Scope 逆序释放。
- Kether 路由绑定商品代次；旧代次不能解析或执行新代次的 action。

## 常见坑

- Guard API 版本跟随 `KlibGuard.jar`，不要和普通 Klib 模块或 Klib Gradle 插件版本混用。
- API 只承诺本页列出的生命周期类型。Guard runtime 中的协议和 JNI 类型**不是**商品 API。
- 把 Guard API 或 Core 打进商品 JAR 会造成类身份冲突。

## 相关页面

- [Core](Core)：`Scope`、调度、事件与日志能力
- [Script](Script)：`GuardKetherInterop` 与共享 Kether action
- [构建与打包](Build#guard-商品)：用 `guardProduct` 构建商品包
- [Klib Gradle 插件](https://github.com/kzheart/klib-gradle-plugin)：公共插件的构建与模块选择
