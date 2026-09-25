# Update 模块

模块名：`update`；制品：`me.kzheart.klib:klib-update`。

为普通 Bukkit/Paper 插件提供管理员确认、后台下载、完整性校验、下次重启安装和启动前配置迁移。
不执行热更新、不主动重启服务器、不处理 Guard 商品或破坏性数据库迁移。签名与渠道鉴权由作者负责。

## 接入

```kotlin
klib {
    libraryVersion.set("<klib-version>")
    modules { update() }
}
```

`update` 带入 `core`、`config`、`command` 及其传递依赖；Gson 与 data-json 一样使用 Bukkit/Paper 宿主提供的实现。
手动依赖时使用 `implementation("me.kzheart.klib:klib-update:<klib-version>")`，自行处理运行时依赖打包和重定位。

从 `KPlugin.startup()` 返回更新器；在 `setup()` 挂载命令。守卫先于业务初始化执行，失败时插件停止启用。
不要在构造器、`onLoad()` 或 `startup()` 工厂方法里提前初始化依赖配置的业务。

```java
import java.net.URI;
import me.kzheart.klib.KPlugin;
import me.kzheart.klib.PluginStartup;
import me.kzheart.klib.command.CommandModule;
import me.kzheart.klib.config.MigrationRunner;
import me.kzheart.klib.config.Migrations;
import me.kzheart.klib.update.ConfigUpgrade;
import me.kzheart.klib.update.HttpUpdateProvider;
import me.kzheart.klib.update.Updater;

public final class ExamplePlugin extends KPlugin {
    private Updater updater;

    @Override
    protected PluginStartup startup() {
        ConfigUpgrade configs = new ConfigUpgrade().file(
            "config.yml",
            "_schema-version: 1\nmessage: default\n",
            new MigrationRunner().add(1, Migrations.rename("old-message", "message")),
            document -> {
                if (document.node("message").raw() == null) {
                    throw new IllegalStateException("message is required");
                }
            });
        updater = Updater.builder(this,
            new HttpUpdateProvider(URI.create("https://downloads.example.org/stable.json")),
            "example update")
            .permission("example.update")
            .configs(configs)
            .build();
        return updater;
    }

    @Override
    protected void setup() {
        CommandModule.install(this);
        commands().register("example", root -> root.literal("update", updater::commands));
        // 配置已经迁移并通过校验，现在才初始化业务。
    }
}
```

`command` 前缀必须与实际挂载路径一致。每个插件一个更新器；不要重复安装命令模块。
没有配置迁移需求时省略 `configs(...)`。`ConfigUpgrade` 只操作登记文件，不能登记目录、父路径或数据目录内的符号链接。
通过 `ConfigModule` 再次加载这些配置时，也要提供相同的 `MigrationRunner`，避免加载器把新 schema 当成不支持的版本。

## 发布描述与渠道

内置 `HttpUpdateProvider` 从 HTTPS URL 读取一个 JSON 版本描述。描述和下载都要求 HTTPS，限制重定向次数，
设置连接/读取超时；描述上限 1 MiB，制品默认上限 256 MiB，可通过 `maxDownloadBytes(...)` 修改。

```json
{
  "pluginName": "ExamplePlugin",
  "version": "2.0.0",
  "channel": "stable",
  "downloadUrl": "https://downloads.example.org/ExamplePlugin-2.0.0.jar",
  "size": 123456,
  "sha256": "填入制品真实的64位小写SHA256十六进制摘要",
  "notes": "重命名配置 old-message 为 message，保留服主自定义值。",
  "fromVersions": ["1.0.0", "1.1.0"],
  "minecraftVersions": ["1.20.4", "1.21.4"],
  "minJava": 17,
  "migration": "AUTOMATIC",
  "configSchemas": {"config.yml": 1}
}
```

`size` 和 `sha256` 必须对应最终打包后的 JAR。版本是作者定义的精确标识，不比较版本号大小：
更新源负责选择候选版本，`fromVersions` 明确允许的升级来源，`minecraftVersions` 是经过作者验证的精确平台版本列表。
返回当前版本表示没有新版；自定义 Provider 也可返回 `null`。未知环境、缺失允许列表、渠道不匹配都不能一键安装。

迁移声明：

| `migration` | 行为 |
| --- | --- |
| `NONE` | 无破坏性配置迁移，`configSchemas` 留空 |
| `AUTOMATIC` | 提供目标 schema；新版必须登记对应迁移，缺少路径时启动失败 |
| `MANUAL` | 配置或数据库需要人工处理；可仅下载，不能进入自动安装目录 |

旧版只能核查声明，无法提前执行新版代码。作者必须在新版保留启动守卫，提供完整迁移链；不能通过声明让旧版证明任意新版的业务正确性。

实现 `UpdateProvider` 可使用自己的下载服务、鉴权 API 或其他渠道。`check(UpdateRequest)` 和 `download(UpdateRelease)`
都在专用工作线程执行；下载返回 `InputStream`，Klib 关闭它并验证大小、摘要与插件身份。
使用 `UpdateRelease.builder(...)` 构造不可变描述。自定义 Provider 必须自行设置网络超时、响应限制与鉴权规则，避免泄露凭据。
`UpdateRequest.channel` 可用于选择不同渠道的描述地址；固定 URL 的内置 Provider 不会自动改写 URL。

## 管理命令与提醒

以下命令均要求作者指定的权限，默认 `<插件名小写>.update`。聊天按钮走相同命令与权限检查，控制台显示可复制命令。

| 命令 | 行为 |
| --- | --- |
| `/example update check` | 异步检查并显示更新说明 |
| `/example update info` | 查看当前候选、兼容性与迁移影响 |
| `/example update confirm [token]` | 确认已查看的具体版本，下载、备份旧 JAR 并暂存，等待重启 |
| `/example update status` | 查看待安装、迁移或运行状态 |
| `/example update cancel [token]` | 取消尚未安装的更新，不删除备份 |
| `/example update ignore [token]` | 忽略当前候选的自动提醒 |
| `/example update download [token]` | 仅下载到数据目录，不自动安装，供手动迁移使用 |

管理员先查看说明，再确认；确认有效期 10 分钟。点击按钮携带 token，手工命令可省略，使用该管理员最近查看的版本。
确认时重新查询源，版本、摘要、更新说明或兼容性变化都会使确认失效。不能用旧按钮批准另一个发布。
取消按钮也绑定发布；不删除被外部工具改动的待安装文件。一个插件同一时刻只处理一个操作。

默认启动后 5 秒异步检查，以服务端 tick 计时每 6 小时再检查一次；卡顿或暂停会推迟检查。
有权限的玩家登录后会收到按钮提醒，同一玩家同一发布在 24 小时内最多一次。忽略记录与提醒时间会持久化。
网络检查失败只报告警告，不阻止插件业务运行。

服主可停服编辑 `plugins/<插件名>/.klib-update/settings.properties`：

```properties
automatic-checks=false
channel=stable
```

只关闭自动检查时，手动检查命令仍可用。切换测试渠道也需要更新源能够返回该渠道的描述。

## 安装、迁移与恢复边界

运行期不覆盖已加载 JAR。Klib 在插件目录顶层寻找名称与运行版本唯一匹配的原始 JAR，忽略 Paper 重映射缓存，
使用服务端配置的更新目录，以原安装文件名暂存。插件名、入口、依赖、加载顺序、API 声明或 libraries/provides 变化时，
拒绝一键安装，要求服主停服手动升级。Paper 独立加载器的 `paper-plugin.yml` 暂不支持。

更新目录被关闭、没有写入权限、已有同名待安装文件时，拒绝安装。文件先写 `.part`，校验并落盘后，
通过同文件系统硬链接原子发布为 `.jar`；文件系统不支持硬链接或所需原子操作时失败，不退化为复制半个 JAR。
平台在下次启动时替换插件。平台自己的复制过程不属于 Klib 的事务，因此仍需保留旧 JAR 备份。

状态分别记录为 `PREPARED`（准备提交）、`READY`（等待重启）、`MIGRATING`、`MIGRATED`、`ACTIVE` 或 `FAILED`。
`ACTIVE` 表示配置迁移与 `setup()` 已成功返回，不代表未来所有异步业务都不会失败。

配置用现有 `_schema-version` 与 `MigrationRunner` 顺序升级。新 JAR 启动后，先核对批准制品摘要和声明的迁移，
再备份、准备全部候选、校验、提交，最后才执行业务 `setup()`。迁移回调只允许修改传入的 YAML 文档，
验证回调只读取文档并在错误时抛异常；都不得自行写文件、数据库或触发业务。

`.klib-update` 保留以下恢复材料：

- `pending.properties`：批准的版本描述、安装阶段、旧 JAR 的位置和摘要。
- `jar-backups/`：原插件 JAR。
- `preflight-backups/` 和 `latest-preflight.txt`：执行 schema 迁移前的登记配置快照与摘要。
- `config-backups/`、`migration.properties`：多文件提交前的内容与恢复日志。
- `downloads/`：仅供手动安装的下载，服务器不会自动加载这里的文件。

准备或验证失败不提交配置。部分配置提交失败时尝试恢复原内容；如果文件已经被外部修改，停止自动恢复，避免覆盖服主的新编辑。
检测到更新启动中断或失败时停止新版启用，保留日志，要求人工检查。不会自动重启、切回旧 JAR 或恢复数据库。

人工恢复步骤：

1. 停止服务器，保留故障日志和整个 `.klib-update` 目录。
2. 根据 `pending.properties` 把经过摘要核验的旧 JAR 恢复到原安装路径，移走更新目录中对应待安装文件。
3. 根据本次配置快照恢复匹配的旧配置；标为 `ABSENT` 的文件原先不存在。不要只恢复 JAR。
4. 归档并移走 `pending.properties` 和本次 `migration.properties`，再启动并确认业务。

备份不自动删除，服主确认运行正常后可归档清理。数据库、未登记文件、外部系统以及新版业务已经产生的写入不在回滚范围内。
