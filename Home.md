# Klib 使用文档

Klib 是面向 Bukkit、Spigot 与 Paper 插件的模块化 Java 基础库。以 `KPlugin` 与 `Scope` 管理生命周期，按需组合命令、配置、物品、界面、数据与脚本能力。

本 Wiki 提供接入指南与模块用法；项目概览见 [仓库 README](https://github.com/kzheart/klib#readme)，版本记录见 [更新日志](https://github.com/kzheart/klib/blob/main/CHANGELOG.md)。公共 Java 制品保持 Java 8 API 与字节码边界，实际运行所需的 Java 版本由目标服务端决定。

## 从这里开始

| 入口 | 内容 |
| :--- | :--- |
| [开始使用](Getting-Started) | 项目配置、插件入口、模块安装与首次构建 |
| [构建与打包](Build) | Gradle 插件、模块选择、依赖闭包与重定位 |
| [组件与注解](Annotations) | 作用域、功能组件与各模块声明入口 |
| [故障排查](Troubleshooting) | 依赖解析、启动、重载与线程问题 |

## 模块索引

| 模块 | 主要能力 |
| :--- | :--- |
| [Core](Core) | 插件与作用域、组件、事件、调度、冷却与加权随机 |
| [Config](Config) | YAML 映射、原值树、迁移与原子重载 |
| [Lang](Lang) | 多语言、占位符、富文本与宿主 Adventure 适配 |
| [Command](Command) | 命令树、注解、权限、建议、帮助样式与业务异常策略 |
| [Item](Item) | 物品构建、标签、编解码与外部物品适配 |
| [Data](Data) | 存储契约、迁移、玩家缓存及 JSON、SQLite、MySQL、PostgreSQL 后端 |
| [UI](UI) | 菜单、分页、投放区、聊天面板与输入 |
| [Script](Script) | Kether 动作、编译检查、作用域执行与可选宿主互操作 |
| [Hook](Hook) | Vault、PlayerPoints、XConomy、PlaceholderAPI 与消耗奖励 |
| [Compat](Compat) | 版本能力发现、实现选择与数据包侧边栏 |
| [Remote](Remote) | 插件日志、Incident 与离线交付客户端 |
| [Guard-API](Guard-API) | 受保护商品生命周期与门户级 Kether Broker 编译契约 |

## 选择与安装模块

配套的 [Klib Gradle 插件](https://github.com/kzheart/klib-gradle-plugin) 通过 `modules {}` 选择模块及依赖，生成 `plugin.yml` 并完成打包重定位。数据后端和版本适配实现需要单独选择，详见 [构建与打包](Build)。

需要运行时能力的模块还必须在代码中显式安装。普通插件继承 `KPlugin`，覆盖无参 `setup()`，通过 `commands()`、`configs()`、`events()`、`tasks()` 和 `components()` 注册功能；底层作用域通过 `context().scope()` 获取。安装顺序和资源归属见各模块文档。

资源由所属作用域管理，关闭时统一释放。异步结果访问 Bukkit 状态前，需要显式回到主线程。命令在插件启动时声明，配置重载只更新业务状态；完整契约见 [Command](Command#启动注册配置重载与逻辑停用)。

## 常用交互能力

- [命令帮助](Command#自动帮助与主命令入口)：注解路由、用途说明、权限过滤与自动分页。
- [命令模块](Command)：帮助预设、自定义布局、命令预填与业务异常策略。
- [UI 模块](UI)：物品栏菜单、可点击聊天面板与聊天输入。

## 源码与反馈

- [Klib 仓库](https://github.com/kzheart/klib)
- [Klib Gradle 插件](https://github.com/kzheart/klib-gradle-plugin)
- [问题与建议](https://github.com/kzheart/klib/issues)
- [与源码同步维护的文档](https://github.com/kzheart/klib/tree/main/docs)

公共仓库使用 Apache License 2.0，维护公共 Java 模块及最小 Guard API；Guard runtime、Native、Collector 与生产部署配置属于私有仓库。
