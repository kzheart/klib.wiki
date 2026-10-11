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

- 自行应用 Kotlin JVM 编译插件。
- 把所选版本的 `kotlin-stdlib` 显式加入 `klibEmbedded`。
- 可用 `relocate("kotlin", "kotlin")` 把标准库隔离到项目的 `libs.kotlin`。
- Java 与 Kotlin 的 JVM 目标版本应一致。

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

## TabooLib 脚本互操作

- 普通插件需要 TabooLib 脚本互操作时使用 `ketherInterop(true)`。
- Guard 商品使用相同的 DSL 开关，但通过门户 Broker 连接。具体代码见 [Script](Script)。
