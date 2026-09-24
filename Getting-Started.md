# 快速开始

下面创建一个提供 `/example` 命令的插件。编译目标为 Spigot 1.12.2、Java 8；构建使用 JDK 21 和 Gradle 9.6.1。服务器所需 Java 版本取决于服务器自身，库的 Java 8 字节码不意味着新版服务器能在 Java 8 上启动。

## 默认作用域入口

插件覆盖无参 `setup()`，在启动处执行 `ConfigModule.install(this)`、`CommandModule.install(this)`，随后通过 `commands().register(handler)` 等实例服务使用模块，无需每次传 Scope。
完整可编译工程与构建命令见 [组件与注解 API](Annotations)。下面示例通过 `libraryVersion` 显式选择 Klib 版本。

## 1. 配置仓库

创建 `settings.gradle.kts`：

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven("https://hub.spigotmc.org/nexus/content/repositories/snapshots/")
        maven("https://repo.codemc.io/repository/maven-public/")
    }
}
rootProject.name = "ExamplePlugin"
```

## 2. 配置构建

创建 `build.gradle.kts`：

```kotlin
plugins {
    id("me.kzheart.klib") version "<gradle-plugin-version>"
}
group = "com.example"
version = "1.0.0"

klib {
    libraryVersion.set("<klib-version>")
    name("ExamplePlugin")
    main("com.example.plugin.ExamplePlugin")
    version(project.version.toString())
    targetPackage("com.example.plugin")
    noApiVersion() // 目标 1.12.2 不生成 api-version
    modules {
        command()
    }
}
dependencies {
    compileOnly("org.spigotmc:spigot-api:1.12.2-R0.1-20180712.012057-156") {
        isTransitive = false
    }
}
```

`noApiVersion()` 用于本例的 1.12.2 目标。面向其他版本时，按实际服务器 API 设置版本，不能直接使用只存在于新版本的 Bukkit 方法。

`command()` 会引入命令模块及其 Core、Config、Lang 依赖。模块进入产物后，仍需在代码中安装命令能力。

## 3. 编写入口

创建 `src/main/java/com/example/plugin/ExamplePlugin.java`：

```java
package com.example.plugin;

import me.kzheart.klib.KPlugin;
import me.kzheart.klib.command.CommandModule;

public final class ExamplePlugin extends KPlugin {
    @Override
    protected void setup() {
        CommandModule.install(this);
        commands().register(new ExampleCommands());
    }
}
```

再创建 `src/main/java/com/example/plugin/ExampleCommands.java`：

```java
package com.example.plugin;

import me.kzheart.klib.command.annotation.Command;
import me.kzheart.klib.command.annotation.Permission;
import me.kzheart.klib.command.annotation.Route;
import org.bukkit.command.CommandSender;

@Command("example")
@Permission("exampleplugin.use")
public final class ExampleCommands {
    @Route("")
    public void run(CommandSender sender) {
        sender.sendMessage("Klib 已就绪");
    }
}
```

`KPlugin` 已管理启用和关闭入口。覆盖无参 `setup()`，不要覆盖 `onEnable` 或 `onDisable`。
`commands()`、`configs()`、`events()`、`tasks()` 注册的资源随插件关闭或重建自动释放。

`CommandModule.install(this)` 按插件名发现 `plugin.yml` 中的命令并使用默认命令消息；命令要求
`exampleplugin.use` 权限。注解规则见 [组件与注解](Annotations)，自定义消息见 [Lang](Lang) 和 [Command](Command)。

## 4. 构建并部署

项目有 Gradle Wrapper 时执行：

```bash
./gradlew clean shadowJar
```

新建项目可以先用已安装的 Gradle 9.6.1 生成 Wrapper：

```bash
gradle wrapper --gradle-version 9.6.1
```

将 `build/libs/ExamplePlugin-1.0.0-all.jar` 放入服务器的 `plugins` 目录并启动服务器。不要部署不含依赖的普通 JAR。

在控制台执行 `example`，或由有权限的玩家执行 `/example`，命令返回 `Klib 已就绪`。

## 5. 添加配置

在 `setup()` 中调用 `ConfigModule.install(this)`，再用 `configs().load(Settings.class)` 加载标注了 `@ConfigFile` 的类型化配置，默认文件放在 `src/main/resources/defaults/`，详见 [Config](Config)。需要重新建立资源时，可用 `config.onChange(this::rebuild)`，旧资源会先释放再重新安装。
