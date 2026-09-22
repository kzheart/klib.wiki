# Klib 使用文档

Klib 是面向 Bukkit、Spigot 和 Paper 插件的 Java 8 模块化基础库。

本文档适用于 **Klib 0.5.0**、**Klib Gradle 插件 0.5.1**；Guard API 使用独立版本 **0.2.0**。

## 0.5.0

[组件与注解 API](Annotations) 提供默认作用域、功能组件和各模块声明入口。
对应 [0.5.0 发布源码](https://github.com/kzheart/klib/tree/klib-v0.5.0)，已发布至 Maven Central。使用 Gradle 插件 0.5.1 时显式设置 `libraryVersion.set("0.5.0")`。

## 开始使用

- [快速开始](Getting-Started)：创建插件、安装模块并构建 JAR。
- [构建与打包](Build)：模块选择、依赖、重定位与产物。
- [故障排查](Troubleshooting)：依赖解析、启动、重载和线程问题。

## 模块

| 模块 | 用途 |
| --- | --- |
| [Core](Core) | 生命周期、作用域、事件和调度 |
| [Config](Config) | YAML 配置、重载、迁移和目录注册表 |
| [Lang](Lang) | 语言文件、富文本、占位符和消息路由 |
| [Command](Command) | 命令树、参数、权限和补全 |
| [Item](Item) | 物品构建、标签、背包操作和编码 |
| [Data](Data) | 存储接口、JSON、JDBC、SQLite、MySQL 和玩家缓存 |
| [UI](UI) | 物品栏菜单、分页、投放区和聊天输入 |
| [Script](Script) | Kether 脚本、自定义语句和互操作 |
| [Hook](Hook) | Vault、PlayerPoints、XConomy 和 PlaceholderAPI |
| [Compat](Compat) | 版本实现选择和能力查询 |
| [Remote](Remote) | 日志、Incident 和异步交付 |
| [Guard-API](Guard-API) | Guard 商品的公开生命周期契约 |

## 模块使用方式

Gradle 中的 `modules {}` 负责选择和打包依赖。需要运行时能力的模块还必须在代码中安装，例如先调用 `ConfigModule.install(...)` 再调用 `scope.config(...)`。

普通插件继承 `KPlugin`，在 `setup(Scope root)` 中安装功能资源。Scope 管理事件、任务、命令等资源的释放。异步结果访问 Bukkit 状态前，需要显式回到主线程。

## 源码

- [Klib 0.5.0](https://github.com/kzheart/klib/tree/klib-v0.5.0)
- [Klib Gradle 插件 0.5.1](https://github.com/kzheart/klib-gradle-plugin/tree/gradle-plugin-v0.5.1)
