# Klib 使用文档

Klib 是面向 Bukkit、Spigot 和 Paper 插件的 Java 8 模块化基础库。

[组件与注解 API](Annotations) 提供默认作用域、功能组件和各模块声明入口。版本记录见 [CHANGELOG](https://github.com/kzheart/klib/blob/main/CHANGELOG.md)。

命令可通过 `@Command(value = "mail", help = true)` 自动生成分页帮助；主命令显示帮助、GUI 使用 `open` 子命令的声明见 [Command](Command#自动帮助与主命令入口)。

## 开始使用

- [快速开始](Getting-Started)：创建插件、安装模块并构建 JAR。
- [构建与打包](Build)：模块选择、依赖、重定位与产物。
- [故障排查](Troubleshooting)：依赖解析、启动、重载和线程问题。

## 模块

| 模块 | 用途 |
| --- | --- |
| [Core](Core) | 生命周期、作用域、事件、调度、冷却和加权随机 |
| [Config](Config) | YAML 配置、重载、迁移和目录注册表 |
| [Lang](Lang) | 语言文件、富文本、占位符和消息路由 |
| [Command](Command) | 命令树、参数、权限和补全 |
| [Item](Item) | 物品构建、标签、背包操作、编码和外部物品适配 |
| [Data](Data) | 存储接口、JSON、JDBC、SQLite、MySQL 和玩家缓存 |
| [UI](UI) | 物品栏菜单、分页、投放区、聊天控制面板和聊天输入 |
| [Script](Script) | Kether 嵌套动作、作用域执行与取消、显式旧配置兼容、可选侧边栏/JavaScript 宿主、独立异步上下文安装和互操作 |
| [Hook](Hook) | Vault、PlayerPoints、XConomy、PlaceholderAPI，以及消耗与奖励 |
| [Compat](Compat) | 版本实现选择、能力查询和数据包侧边栏 |
| [Remote](Remote) | 日志、Incident 和异步交付 |
| [Guard-API](Guard-API) | Guard 商品的公开生命周期契约 |

## 模块使用方式

Gradle 中的 `modules {}` 负责选择和打包依赖。需要运行时能力的模块还必须在代码中安装，例如先调用 `ConfigModule.install(...)` 再调用 `scope.config(...)`。

普通插件继承 `KPlugin`，覆盖无参 `setup()`，通过 `commands()`、`configs()`、`events()`、`tasks()` 和 `components()` 注册功能，这些资源随插件关闭或重建自动释放；需要底层 Scope 时使用 `context().scope()`。异步结果访问 Bukkit 状态前，需要显式回到主线程。

## 源码

- [Klib](https://github.com/kzheart/klib)
- [Klib Gradle 插件](https://github.com/kzheart/klib-gradle-plugin)

数据存储支持 JSON、SQLite、MySQL 与 PostgreSQL；接入与事务说明见 [Data](Data)。
