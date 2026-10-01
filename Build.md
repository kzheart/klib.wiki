# 构建与打包

Gradle 插件版本与 Klib 库版本相互独立。插件内置的默认库版本可能落后于最新发布，建议始终通过 `libraryVersion.set(...)` 显式指定，版本记录见 [CHANGELOG](https://github.com/kzheart/klib/blob/main/CHANGELOG.md)。

## 仓库与基础配置

完整的 `settings.gradle.kts`、Spigot API 和插件入口配置见 [快速开始](Getting-Started)。插件解析仓库位于 `pluginManagement.repositories`，普通依赖仓库位于 `dependencyResolutionManagement.repositories`，两者需要分别配置。

插件 DSL 生成 `plugin.yml`，不需要再手工维护另一份同名文件。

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

可选方法：

- `core()`、`config()`、`lang()`、`command()`。
- `item()`、`data()`、`ui()`、`script()`、`hook()`、`remote()`。
- `data { json(); jdbc(); sqlite(); mysql(); postgresql() }`，只选择需要的后端。
- `compat()`、`compatV1_12()`、`compatV1_20()`、`compatV1_21()`、`compatV26()`。
- `none()`：不选择 Klib 模块。

依赖闭包自动补齐。例如 command 包含 lang、config、core，ui 包含 item、core。`data()` 本身不包含生产存储后端。`compat()` 本身不包含版本实现。

## 第三方依赖

插件只打包自动选择的 Klib 模块，以及显式放在 `klibEmbedded` 中的依赖。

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

普通 `implementation`、`runtimeOnly` 和 `compileOnly` 不会自动进入最终 JAR。使用 `modules {}` 后不需要重复声明 Klib `implementation`。

Kotlin 项目需要自行应用 Kotlin JVM 编译插件，并把所选版本的 `kotlin-stdlib` 显式加入 `klibEmbedded`。使用 Gradle 插件 0.6.1 或更新版本时，可用 `relocate("kotlin", "kotlin")` 将标准库隔离到项目的 `libs.kotlin`；0.6.1 修复了单段包名重复重定位导致的类路径错误。Java 与 Kotlin 的 JVM 目标版本应一致。

选择 item 或 ui 时需要 CodeMC 仓库以解析 Item-NBT-API。Gson、SQLite JDBC 按宿主依赖处理；MySQL Connector/J 随 `mysql()` 加入，pgJDBC 随 `postgresql()` 加入并自动重定位。

## 重定位与产物

不同插件使用不同 `targetPackage`。Klib 会重定位到 `<targetPackage>.libs.klib`；不要让多个插件共享未重定位的 Klib 类。

```bash
./gradlew clean shadowJar
```

部署 `build/libs/<项目>-<版本>-all.jar`。打包依赖报告位于 `build/reports/klib/bundle-report.txt`。

## 不使用 Klib Gradle 插件

可以直接声明 Maven 制品：

```kotlin
dependencies {
    implementation("me.kzheart.klib:klib-core:<klib-version>")
    implementation("me.kzheart.klib:klib-config:<klib-version>")
}
```

这种方式需要自己的构建流程负责打包、重定位、Bukkit API 和 plugin.yml。仅声明依赖不代表最终 JAR 已包含运行时类。

## Guard 商品

Guard 商品使用 [Guard API](Guard-API)，由门户提供 Core 与 API；不是普通 Bukkit 主类。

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

产物为 `build/libs/<项目>-<版本>-guard.jar`，入口描述自动生成。不要将 Guard API 或 Core 打入商品包，不要将商品包直接放入 Bukkit 的 plugins 目录。

普通插件需要 TabooLib 脚本互操作时使用 `ketherInterop(true)`；Guard 商品使用相同 DSL 开关，但通过门户 Broker 连接，具体代码见 [Script](Script)。

## 平台选择

公共内核为 `klib-platform`。Bukkit/Paper 的 `klib-core` 传递依赖 `klib-platform-bukkit`；
配置、数据、lang-core 只依赖公共内核。Velocity 选择 `klib-platform-velocity`，并自行生成
Velocity 插件声明，不使用只面向 Bukkit 的 plugin.yml 生成配置。
具体生命周期、代码入口和依赖选择见 [Platform](Platform)。

Velocity 的适配器与宿主使用同一份 Adventure 类型；最终 JAR 排除 net.kyori 依赖，不重定位该原生 API。
Klib 和 SnakeYAML 仍按插件命名空间嵌入并重定位。
