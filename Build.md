# 构建与打包

用 Klib Gradle 插件选择模块、生成 `plugin.yml`、重定位并打包出可部署的 JAR。

- Gradle 插件版本与 Klib 库版本**相互独立**。
- 插件内置的默认库版本可能落后于最新发布，建议始终用 `libraryVersion.set(...)` 显式指定。版本记录见 [CHANGELOG](https://github.com/kzheart/klib/blob/main/CHANGELOG.md)。

## 正式发布依赖

- 发布和部署业务插件时，`libraryVersion` 指向 Maven Central 已发布的版本。
- 新增库功能应先发布新版本，再升级插件依赖。
- CI 与部署构建不需要 Klib 源码目录，不通过 `includeBuild` 或 `mavenLocal` 替换正式依赖。
- Klib 仓库自身验证发布制品的本地 Maven 任务属于库的发布检查，不能代替业务插件从正式仓库解析依赖的验证。

## 仓库与基础配置

完整的 `settings.gradle.kts`、Spigot API 和插件入口配置见 [快速开始](Getting-Started)。

- 插件解析仓库在 `pluginManagement.repositories`，普通依赖仓库在 `dependencyResolutionManagement.repositories`，**两者需要分别配置**。
- 插件 DSL 生成 `plugin.yml`，不需要再手工维护另一份同名文件。

| 配置 | 用途 |
| --- | --- |
| `name(...)` | Bukkit 插件名，默认 Gradle 项目名 |
| `main(...)` | 普通插件必填的主类全限定名 |
| `version(...)` | 插件版本，默认 project.version |
| `targetPackage(...)` | 内嵌 Klib 与依赖的重定位根包 |
| `apiVersion(...)` / `noApiVersion()` | 设置或省略 api-version |
| `depend(...)` / `softdepend(...)` | Bukkit 依赖和可选依赖的加载顺序 |
| `libraryVersion(...)` | 覆盖默认库版本；需要自行确认版本组合 |

## 模块选择

```kotlin
klib {
    libraryVersion.set("<klib-version>")
    modules {
        command()
        data {
            sqlite()
        }
        compatV1_12()
    }
}
```

| 类别 | 方法 |
| --- | --- |
| 基础 | `core()`、`config()`、`lang()`、`command()` |
| 功能 | `item()`、`data()`、`ui()`、`script()`、`hook()`、`remote()` |
| 数据后端 | `data { json(); jdbc(); sqlite(); mysql(); postgresql() }`，只选需要的 |
| 版本适配 | `compat()`、`compatV1_12()`、`compatV1_20()`、`compatV1_21()`、`compatV26()` |
| 无 | `none()`：不选择 Klib 模块 |

依赖闭包自动补齐：

- `command` 包含 lang、config、core；`ui` 包含 item、command、core。
- `data()` 本身**不包含**生产存储后端。
- `compat()` 本身**不包含**版本实现。

## 第三方依赖

插件以所选 Klib 模块和默认 Kotlin 标准库为显式内嵌根，打包这些根的运行时依赖闭包，以及显式放在 `klibEmbedded` 中的依赖。

```kotlin
dependencies {
    // 由服务器提供，不打包。
    compileOnly("org.spigotmc:spigot-api:1.12.2-R0.1-20180712.012057-156") {
        isTransitive = false
    }
    // 用真实的第三方坐标替换下面的示意值。
    // klibEmbedded("group:artifact:version")
}
```

- 普通 `implementation`、`runtimeOnly`、`compileOnly` **不会**自动进入最终 JAR。
- 使用 `modules {}` 后不需要重复声明 Klib `implementation`。

| 依赖 | 处理方式 |
| --- | --- |
| Item-NBT-API | 选择 item 或 ui 时需要 CodeMC 仓库来解析 |
| Gson、SQLite JDBC | 按宿主依赖处理 |
| MySQL Connector/J | 随 `mysql()` 加入 |
| pgJDBC | 随 `postgresql()` 加入并自动重定位 |

### 外置 JDBC 驱动

现代 Bukkit/Paper 支持 `plugin.yml` 的 `libraries` 时，可声明：

```kotlin
klib {
    externalLibrary("org.postgresql:postgresql:<pgjdbc-version>", "org.postgresql")
}
```

构建插件把固定 Maven 坐标写进 `libraries`，从内嵌依赖中排除该制品，并停止该包的重定位。驱动由服务端加载，Klib 模块仍分别内嵌和隔离；首次启动前应准备依赖缓存。

同版本库文件可共用服务端缓存，不保证类在整个 JVM 只加载一次。该入口要求服务端具备 Bukkit/Paper 库加载器；Velocity 和独立 Java 程序须由自己的启动环境提供同版本驱动。

### Kotlin 项目

Kotlin/JVM 默认启用，`src/main/kotlin` 与 `src/main/java` 可混编，不需要另加编译插件、标准库或可选 sidecar。Java/Kotlin 默认都输出 Java 8 字节码。

- Kotlin 标准库自动作为内嵌根，按运行时 JVM 变体解析，并与编译依赖版本对齐。
- 所选模块需要的 reflect/coroutines 随显式根的依赖闭包打包；普通 `runtimeClasspath` 不会全部内嵌。
- Kotlin metadata、module 索引、builtins 与运行时命名空间一起重定位，保留 multi-release 条目；不能用普通常量字符串替换代替结构化处理。
- kotlin-reflect 只适配构建插件声明的官方固定运行时版本，并校验字节形状；任意版本、第三方反射 payload 或跨插件类型交换不在保证范围内。

普通 Maven API 的 Kotlin 类型保留公开名称；部署 JAR 的私有运行时才重定位。不要把部署 JAR 当成供其他插件编译的公共 API。当前运行时约束详见 [构建插件文档](https://github.com/kzheart/klib-gradle-plugin/blob/main/docs/gradle-plugin.md)。

## 重定位与产物

- 不同插件使用不同 `targetPackage`。Klib 会重定位到 `<targetPackage>.libs.klib`。
- **不要让多个插件共享未重定位的 Klib 类。**

```bash
./gradlew clean shadowJar
```

| 产物 | 路径 |
| --- | --- |
| 部署用 JAR | `build/libs/<项目>-<版本>-all.jar` |
| 打包依赖报告 | `build/reports/klib/bundle-report.txt` |

## 不使用 Klib Gradle 插件

可以直接声明 Maven 制品：

```kotlin
dependencies {
    implementation("me.kzheart.klib:klib-core:<klib-version>")
    implementation("me.kzheart.klib:klib-config:<klib-version>")
}
```

这种方式由自己的构建流程负责打包、重定位、Bukkit API 和 plugin.yml。**仅声明依赖不代表最终 JAR 已包含运行时类。**

## Guard 商品

Guard 商品使用 `klib-guard-api`，由门户提供 Core 与 API，不是普通 Bukkit 主类。

```kotlin
klib {
    targetPackage("com.example.cloud")
    modules {
        core()
    }
    guardProduct {
        entrypoint("com.example.cloud.CloudExample")
    }
}
```

声明目标服务器 API 后执行：

```bash
./gradlew clean guardProductJar
```

- 产物为 `build/libs/<项目>-<版本>-guard.jar`，入口描述自动生成。
- **不要**把 Guard API 或 Core 打入商品包。
- **不要**把商品包直接放进 Bukkit 的 plugins 目录。
- Java 宿主 API 与商品内部的标准库用法仍可使用；跨父加载器 Klib API 暴露待私有化 Kotlin 类型时构建会明确拒绝。
- 完整 reflect/coroutines 组合还受当前 Guard 条目上限和 multi-release 限制，不能把普通 Bukkit JAR 的成功推导为 Guard 商品兼容。
- Guard 合同没有在本次构建改动中放宽；需要这类组合时先调整宿主合同并单独验证。

## TabooLib 脚本互操作

- 普通插件需要 TabooLib 脚本互操作时使用 `ketherInterop(true)`。
- Guard 商品使用相同的 DSL 开关，但通过门户 Broker 连接。具体代码见 [Script](Script)。
