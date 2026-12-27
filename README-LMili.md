# Grim — LMili 适配版

- 原仓：https://github.com/GrimAnticheat/Grim （克隆时 HEAD `3608526`，2026-12-26，baseVersion 2.3.75）
- 协议：GPL-3.0，保留原仓 `LICENSE` 与署名
- 上游已有完整 Folia 支持：`scheduler/folia/` 一套
  entity/region/global/async scheduler，平台检测为
  `io.papermc.paper.threadedregions.RegionizedServer` 类存在即 Folia。
  LMili 基于 Folia，该检测在 LMili 上应命中 Folia 路径；
  本适配保留 Folia 路径，未引入 LMili 统一调度适配层。

## 改动清单

- 新增 `bukkit/src/main/resources/lmili.json`：id `lmili.grim`，
  通用插件声明
  `"mainClass":"ac.grim.grimac.platform.bukkit.GrimACBukkitLoaderPlugin"`，
  trust `LOCAL`，dependencies `[]`，version `2.3.75`。随 bukkit 模块
  资源进 shadow jar 根目录。
- plugin.yml 由 de.eldoria.plugin-yml 生成（`foliaSupported = true`
  已有）；`bukkit/build.gradle.kts` 的 `processResources` 在生成的
  `folia-supported:` 行后追加 `mili-supported: true`。
- `bukkit/build.gradle.kts`：新增
  `compileOnly("io.github.xucy10:lmili-api:26.2-R0.3")`
  （与已有 paper-api compileOnly 双依赖，运行时由服务端提供）。
- CI 构建加 `--no-configuration-cache`：上游开启了 configuration
  cache，而 processResources 的 filter 闭包与之不兼容。

## 已知限制（未改，如实记录）

- 自建线程保留：common 模块多处单线程 executor（ServerStall、
  datastore 的 recovery/maintenance/ownership heartbeat、toggle flush
  等）、PacketEvents 自有线程。均未改走 LMili 统一调度。
- 非 Folia 的 Bukkit scheduler 实现（`scheduler/bukkit/`）保留，
  LMili 上不应被选中（取决于上述类检测是否命中，未实机验证）。
- PacketEvents 为软/硬依赖（取决于 shadePE 构建开关，默认未 shade
  时 depend packetevents），LMili 上需另装 PacketEvents 的 LMili 适配版。

## 验证结果

- 仅静态核查：lmili.json 为合法 JSON 且 mainClass 类文件存在；
  workflow YAML 合法；jar 名 `grimac-bukkit-<version>.jar` 与
  workflow 的 `bukkit/build/libs/grimac-*.jar` 匹配。
- 按用户指令未做本地构建，构建与 jar 内含 lmili.json/plugin.yml
  的 mili-supported 由 CI（JDK 25，`bash gradlew :bukkit:shadowJar`）
  验证。
- 未做 LMili 实机运行验证，Folia 类检测在 LMili 上是否命中待实机确认。
