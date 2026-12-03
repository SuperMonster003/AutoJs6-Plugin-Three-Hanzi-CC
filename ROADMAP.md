# AutoJs6 OpenCC 插件 Roadmap

> 本项目已于 2026-12 停止维护, 以下未勾选的条目没有实施.

更新日期: 2026-10-16

本文档是 OpenCC 插件从"单一转换服务"逐步演进为"文档完善, 工程可靠, 能力可扩展"的中文转换方案的执行清单. 每个条目只有在代码/文档与可验证的验收条件同时满足后才可勾选.

关联记录 (2026-10-15): MCP Server 插件路线图 (`D:/idea-projects/AutoJs6-Plugin-MCP-Server/ROADMAP.md`) 的 P12 选定本插件为插件自描述工具契约的首批试点: 新增实现宿主 `plugin-api/plugin-tool-api` 的服务, 声明短名为 `opencc` 的工具 (如转换, 列出可用配置), 供 MCP, Agent 与脚本 API `plugins.tools` 调用, 并先用它走通目录, 调用, 校验与脚本 API 的主链路 (决策 D29 - D36). 已在 M7 实施 (2.1.0).

## 状态与证据规则

- `[x]`: 已完成, 且本仓库存在可复核证据 (代码, 测试, 脚本或生成产物).
- `[ ]`: 尚未完成; 括号中的 `插件` / `API` / `宿主` / `测试` / `发布` / `依赖` 表示主要落点.
- 未勾选条目属于规划意向, 不代表当前版本能力; 标注 "宿主先行" 或 "契约升级" 的条目需等待 AutoJs6 宿主或 opencc-api 契约仓库先行支持.

## 总览

| 里程碑 | 状态 | 核心结果 | 主要落点 |
|---|---|---|---|
| M0 基线插件 | 已完成 | OpenCC 转换服务与多语言资源 | 插件/发布 |
| M1 文档与发布体验 | 已完成 | 用户导向文档, 文档 CI 与首个整改版本 | 发布 |
| M2 工程化与持续集成 | 已完成 | 构建/测试流水线与发布物料脚本化 | 测试/发布 |
| M3 转换能力增强 | 开发完成, 待宿主发布 | 类型枚举, 批量与链式转换, 本地化说明, 自定义词典评估 | API/插件/宿主 |
| M4 运行时与生态演进 | 已启动 | 官方 OpenCC 原生后端, 上游自动跟进, 16 KB 适配与词典生态 | 依赖/插件/测试/宿主/发布 |
| M5 插件与独立 App 双形态 | 已完成 | v1.3.0 以同一 APK 正式提供共用官方后端的桌面文本转换 UI、原插件入口与十语言无障碍体验 | App/插件/测试/发布 |
| M6 独立 App UI 重设计与设置体系 | 开发完成, 待设备矩阵与发布 | Material 3 统一视觉, 完整设置/关于/版本历史页面, 受控 GitHub 更新检查 | App/测试/发布 |
| M7 AutoJs6 插件工具 opencc_convert | 开发完成, 待发布 | 实现宿主插件工具契约 v1, 供 MCP Server, Agent 与 `plugins.tools` 调用 (MCP Server P12 试点, 6.8.0 发布门) | 插件/测试/宿主 |

依赖顺序:

```text
M0 ──> M1 ──> M2 ──> M3 (契约条目需宿主先行)
        └──────────> M4 (依赖/宿主演进项可与 M2/M3 并行)
M4-D-2 ──> M5 ──> M6 (不要求 M4-D-3/M4-D-4 完成)
```

## M0: 基线插件 (v1.0.0 / v1.0.1, 已完成)

- [x] (插件) OpenCC 插件服务与 AIDL 契约: `ThreeHanziCcService` 响应 `org.autojs.plugin.OPENCC` (category `opencc`), Binder 接口为 opencc-api 的 `IOpenccPlugin`, 提供 `getInfo()` 与 `convert(text, conversionType)` 两个方法 (`app/src/main/java/.../opencc/ThreeHanziCcService.kt`); 另提供 `WakeActivity` 供宿主唤醒插件进程.
- [x] (插件) 14 种 OpenCC 标准转换类型直通 `com.github.brooklet:android-opencc:1.2.2` 转换引擎; 未知类型抛出带本地化文案的 `IllegalArgumentException` (`error_unsupported_conversion_type`).
- [x] (插件) `PluginInfo` 完整上报: id/engine/variant, 版本名与版本号, 作者, 最低宿主版本 (versionCode 3923, 即 AutoJs6 6.7.1 Alpha4) 与 `supportedAbis` 四种架构 (`app/src/main/java/.../opencc/PluginRuntimeInfo.kt`).
- [x] (发布) 按 ABI 拆分的 5 种安装包 (`arm64-v8a` / `armeabi-v7a` / `x86_64` / `x86` / `universal`), 发布文件名附带版本号, 架构与 CRC32 摘要 (`:app:appendDigestToReleasedFiles`).
- [x] (发布) 多语言资源: `strings.xml` 与 `plugin_instruction.md` 覆盖 10 种语言.

验收条件: 在 versionCode 不低于 3923 的 AutoJs6 中安装并启用后, 脚本可直接调用 `opencc` 全局对象的全部方法. (已满足)

## M1: 文档与发布体验 (已完成)

- [x] (发布) README 重构为用户导向结构 (2026-08-31): 简介 / 功能亮点 / 使用方法 / 快速上手 / 转换类型 / 脚本方法 / 如何选择安装包 / 快速自检 / 常见问题 / 权限与安全 / 插件接口 / 开发路线图 / 构建与校验, 10 种语言全部由 JSON 源再生成.
- [x] (发布) CHANGELOG 文案面向用户重写: 每条先讲可感知的结果, 再补技术细节, 10 种语言同步.
- [x] (发布) 文档生成脚本升级至同族插件最新实现 (`.python/generate_markdown.py`): 新增 `--check` 漂移检测, 跨语言键位与列表形状对齐校验, 产物清点与孤儿文件检测, 全角符号与机翻占位符拦截, 以及 `version.properties` 与最新 CHANGELOG 条目的版本对齐校验.
- [x] (发布) `plugin_instruction.md` 纳入生成链路: `.readme/template_plugin_instruction.md` 与同一组 10 语言 JSON 生成全部 11 份 Android 资源产物, 消除双源维护.
- [x] (发布) 新增 `.python/check_markdown.bat` 与 GitHub Actions 工作流 `.github/workflows/markdown.yml`, push/PR 自动校验文档源与生成产物同步.
- [x] (发布) 新建本 ROADMAP.md, 并在 README 增加 "开发路线图" 章节挂链.
- [x] (发布) 构建系统迁移与文档整改一并入库: 使用 `org.autojs.build.platform-versions` 统一解析 Gradle 插件版本, 并通过 foojay 自动解析 JDK; `:app:assembleDebug` 已在 JDK 21 / Gradle 9.5 / AGP 9.2.1 组合下验证通过.
- [x] (发布) 文档整改后的首个对外版本 v1.0.2 (2026-08-31): `version.properties` 与 10 语言 CHANGELOG 已更新, 5 个签名 APK 已完成版本/ABI/CRC32/SHA-256/签名连续性核验, `v1.0.2` 标签与 GitHub Release 已公开发布.
- [x] (发布) 提供插件在 AutoJs6 插件中心内被识别与启用状态的界面截图 (`docs/images/screenshots/plugin-center-enabled.png`), 接入 README 多语言生成链路; 原始 720 x 1280 PNG 未经裁剪或调色, 采集说明与 SHA-256 已记录, 文档生成器同时校验 PNG 格式, 尺寸, 哈希及模板唯一引用.

验收条件: `py .python/generate_markdown.py --check` 在本地与 CI 全绿; 新用户仅凭 README 即可独立完成安装, 选包与生效确认. (已满足)

## M2: 工程化与持续集成 (已完成)

- [x] (测试) 单元测试基础设施与首批 JVM 用例 (2026-08-31): `ConversionTypeContractTest` 双向核对 opencc-api 的 14 个常量与 `android-opencc` 的 `ConversionType` 枚举; `PluginRuntimeInfoTest` 断言版本, 作者, id/engine/variant, `REQUIRES_HOST_VERSION` 与四种 `supportedAbis` 的字段拼装.
- [x] (测试) instrumentation 用例: `ThreeHanziCcServiceTest` 通过 `org.autojs.plugin.OPENCC` 发现并绑定真实 Binder 服务, 断言 `getInfo()` 运行时字段, 对 14 种类型逐一执行 `convert`, 校验 S2T/T2S 结果并覆盖未知类型报错; 本地已在 API 35 arm64-v8a 真机和 API 36 x86_64 模拟器通过, CI 使用 API 35 Google APIs 模拟器分别安装并运行 arm64-v8a 与 x86_64 单架构 APK.
- [x] (测试) GitHub Actions 构建流水线 `.github/workflows/build.yml`: push/PR/手动运行 `:app:testDebugUnitTest`, `:app:assembleDebug` 与 `:app:assembleDebugAndroidTest`; `scripts/ci/verify_apk_variants.py` 校验 5 个 APK 清单及其内部原生 ABI 集合, 上传构建产物后由 `scripts/ci/verify_binder_round_trip.sh` 执行双 ABI Binder 往返矩阵.
- [x] (CI) 清洁环境可复现性修复: 将仅能从开发机 Maven Local 解析的 `org.autojs.build.platform-versions` 1.4.1 替换为 Maven Central 可解析的 `io.github.supermonster003.autojs6-platform-versions` 1.6.0; 使用全新 `GRADLE_USER_HOME` 与空 Maven Local 冷启动验证 Gradle 9.5 / Kotlin 2.3.20 / AGP 9.2.1 组合, 77 个 Gradle 任务及 5 个 APK 变体全部通过.
- [x] (发布) Release 产物脚本化: `scripts/release/prepare_release.py` 一键构建并归集 5 个已签名 APK, 校验版本集合, CRC32, APK/ABI 内容, 签名与签名证书连续性, 原子生成 `SHA256SUMS.txt` 及基于英文 CHANGELOG 的 `RELEASE_NOTES.md`; 7 个标准库测试覆盖完整流程, 缺包, 重复/混包, 错误 ABI, CRC 不一致与跨版本隔离.

验收条件: 主分支每次提交自动完成构建, 单元测试与 APK 变体校验; 发布产物由脚本生成且哈希可追溯. (已满足)

## M3: 转换能力增强 (v1.1.0, 开发完成, 待宿主发布)

- [x] (API/宿主) 转换类型枚举接口 (2026-08-31): opencc-api 在原有两个 AIDL 方法之后追加 `getSupportedConversionTypes()`, 以稳定有序的 `OpenccConversionTypes.ALL` 作为 14 种核心类型的单一契约; 插件同时通过 `PluginInfo.capabilities` 上报契约版本 2 与支持类型. 宿主提供统一读取入口, 对版本 2 插件读取动态结果, 对旧插件或未声明版本 2 的实现回退到契约内置列表.
- [x] (API/插件) 批量转换接口: 新增 `convertBatch(texts, conversionType)`, 每次 Binder 往返按输入顺序转换最多 1024 段文本; 插件在开始处理前统一校验类型和数量, 新宿主使用扩展调用, 旧插件则由宿主透明回退为逐项 `convert`.
- [x] (API/插件/宿主) 链式转换下沉: 新增 `convertChain(text, conversionTypes)`, 单次调用最多顺序执行 32 个核心转换阶段; 宿主的 16 个真正组合方法统一改用显式转换计划, 契约版本 2 插件只需 1 次 Binder 往返, 旧插件仍按原顺序逐阶段执行. `s2twi` 与 `twi2s` 两个直达别名继续使用单次核心转换.
- [x] (插件/宿主) `getInfo()` 填充 `instruction = "@raw/plugin_instruction"`, 由宿主资源解析器按调用方语言读取已有 10 语言 Markdown 说明; 解析器同时支持本地或带包名的 `@string/...` 与 `@raw/...` 引用.
- [x] (插件/依赖) 自定义词典可行性评估: 本地检查 `android-opencc:1.2.2` AAR 后确认其公开 API 仅接受固定 `ConversionType`, 词典与配置从内置 assets 整体复制; 虽然内部私有 JNI 入口接收配置名和数据目录, 但依赖反射与私有符号不具备可维护性. [android-opencc 使用说明](https://github.com/brooklet/android-opencc/blob/master/README.md) 展示的同样是固定枚举接口, 而[官方 OpenCC 转换器接口](https://github.com/BYVoid/OpenCC/blob/master/src/README.md)支持配置文件与搜索路径. 结论: M3 不引入不稳定的自定义词典入口; 后续必须先分叉并重建 Android 封装, 或迁移到公开配置/资源路径的官方 OpenCC JNI 封装, 再在 M4 独立立项.

开发验收已满足: AIDL 原有 `getInfo()` 与 `convert()` 的声明顺序及事务编号保持不变, 插件最低宿主版本仍为 3923; opencc-api 契约测试, 宿主扩展/旧契约双路由测试, 16 个组合计划测试, 资源引用解析测试与插件真实 Binder 测试均已覆盖. 插件测试矩阵已在 4 台真机和 3 个模拟器上通过, 覆盖 arm32/arm64/x86/x86_64 与 Android API 9/10/12/13/15/16. 用户侧的一次往返优化需等待对应 AutoJs6 宿主改动合入并发布, 旧宿主继续使用 v1 接口且转换行为不变.

## M4: 运行时与生态演进 (已启动)

M4 的主线是让插件摆脱停止跟进上游的 `com.github.brooklet:android-opencc:1.2.2` 封装, 由插件直接固定并构建 [BYVoid/OpenCC](https://github.com/BYVoid/OpenCC) 官方源码. 上游同步发生在仓库和 CI 的构建阶段, 已安装插件仍然完全离线转换, 不新增网络权限或设备端动态下载行为.

实施原则:

- 只跟踪 OpenCC 的正式 `ver.*` Release 标签, 不以移动中的 `master` 作为发布输入.
- OpenCC 源码提交, 官方资源 ZIP, 资源清单提交及 SHA-256 必须属于同一个 Release; 任一项不一致即拒绝构建或升级.
- 上游新版本采用逐级放权：M4-D-2 自动生成升级 PR，M4-D-3 在可信控制器核对完整机器门禁后自动合并，M4-D-4 再独立完成签名、Release 与插件索引发布；任一层均保留可立即切回 `pr-only` / `paused` 的熔断能力，不把机器人自批当作安全门禁.
- 第一阶段保持现有 14 种转换类型, AIDL 事务编号, 契约版本 2 和 `default` 变体兼容; 新配置和自定义词典另行升级 API/宿主契约.
- 原生库按四种 ABI 从源码重建并静态链接 C++ 运行时, 最终 APK 不携带外部 `libopencc.so` 或 `libc++_shared.so` 依赖.
- 旧引擎只在迁移期作为差分测试基线保留; 正式提升官方后端为 `default` 后删除旧 AAR, 不长期发布两套重复引擎.

### 推荐实施顺序与升阶门

```text
M4-A 官方后端原型 ──> M4-B 兼容/性能/16 KB ──> M4-C 正式替换与 v1.2.0
          │                                      │
          └─> M4-D-1 只读监视 ──> M4-D-2 自动 PR ──> M4-D-3 自动合并 ──> M4-D-4 自动发版
                                      ├─> M4-E 可选能力
                                      │
                                      └─> M5 双形态 App/UI
```

| 顺序 | 阶段 | 进入条件 | 必须产出 | 升阶条件 |
|---|---|---|---|---|
| 1 | M4-A | M2 构建/测试基线稳定 | 固定官方源码与资源, 自有 JNI/JVM 门面, Binder 无缝切换 | 四 ABI 可构建, 14 类型通过, 正式 APK 不含旧后端 |
| 2 | M4-B | M4-A 可在设备运行 | 新旧差分审阅, 异常/并发测试, 性能与体积报告, 16 KB 三层验收 | 行为差异可解释, 现有矩阵无回归, ELF/ZIP/真实 16 KB 设备全绿 |
| 3 | M4-C | M4-B 全部验收 | 删除迁移基线, 许可证与 10 语言文档, v1.2.0 产物/Release/索引 | 源码标签, 5 APK, 摘要, 签名, Release 与索引一致 |
| 4 | M4-D | 锁定格式在 M4-A 稳定; 自动改写在 M4-C 后启用 | 只读监视、原子升级 PR、可信自动合并控制器、独立签名与发布控制器 | 每一级先完成无副作用/失败关闭验收再放权；可按 `paused` / `pr-only` / `merge` / `release` 降级 |
| 5 | M4-E | 官方后端和上游同步流程稳定 | 新配置/自定义词典/宿主路由的独立契约升级 | 每项先有 API 与旧实现回退测试, 不阻塞主线发布 |
| 6 | M5 | M4-D-2 自动 PR 流程稳定; 不要求 M4-D-3/M4-D-4 或 M4-E 完成 | 同一 APK 同时保留 AutoJs6 插件服务与独立应用入口, 提供完全离线的文本转换 UI | 独立/插件两种入口共用同一后端且可并发运行, 权限/API/签名/五 ABI/16 KB/可访问性/隐私门禁全部通过 |

当前检查点 (2026-09-03): M4-A、M4-B 与 M4-C 已完成；`v1.2.0` 的官方后端发布证据保持归档。
M4-D-2 的原子更新器、升级 PR 正文、最小权限双阶段工作流、显式 Build/Markdown 调度和远端 Actions
建 PR 权限均已落地；当前正式上游仍为 1.4.2，无更新重放保持无漂移。受控 PR #4 已以与正式升级相同
的四路径形状完成端到端生成、全量 Build/Markdown、精确 SHA 等待、可信控制器自动回调和已有 PR
幂等重放，M4-D-2 在线验收完成。M4-D-3 的默认分支可信判定器、读/写 job 隔离、精确 SHA 工作流
证据、资源/许可证门禁、合并前二次判定和离线故障矩阵均已实现；自动回调在远端
`OPENCC_AUTOMATION_MODE=pr-only` 下判定 eligible 且 `merged=false`，写 job 被跳过。`master` 按维护
策略保持不受保护；策略继续固定为 `pr-only`，只有首个真实正式上游升级才可用于一次 `merge` 模式
squash merge/分支清理/降级实跑，受控 fixture 永远不允许写入。M4-D-4 已建立只允许
`master` 的 `opencc-release` Environment 与无副作用可信预检；[run 33709691193](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33709691193)
实际验证现有 Android 签名身份、全部口令以及仅限官方索引仓库的短期 GitHub App token，且 token
吊销后置步骤成功。现已在 `pr-only` 内补充绑定精确远端 `master` SHA 的无发布副作用签名候选路径；
[run 33722685481](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33722685481)
从提交 `42e6fde7fdae5fdd9dbb76e37c09488e0bacbb2a` 清洁重建并验证五个正式签名 APK，上传精确八文件
artifact；同提交的 [Build integrity run 33722663942](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33722663942)
也通过全部构建、API 24、arm64、x86_64 4 KB 与 x86_64 16 KB job，且运行前后 tag、Release、官方
索引与策略均未变化。现已继续实现严格高于发布基线的 draft 提升控制器：它只在未来 `release` 模式
重建候选、显式调度并等待精确 SHA 的五项 Build/一项 Markdown 门禁，再由唯一写 job 创建非 latest
草稿并回读七资产；当前 `pr-only` 只生成无写锁定报告，正式 tag/Release、draft 在线实跑与索引写入
继续保持禁用。M4-D-4 不阻塞 M4-E。

M5-A 至 M5-E 已全部完成。`v1.3.0` / build 20 在同一 APK 中正式加入独立 Launcher 和 14 类型离线
编辑器，同时保持原 Binder 契约、applicationId 与签名证书。签名 minified release 已从 v1.2.0 在
API 24 x86、API 28 armv7、API 35 arm64 和 API 36 x86_64/16 KB 页原地升级，并通过唯一 Launcher、
真实 UI 与原始 Binder 事务探针；远端 Build integrity 全绿。标签、GitHub Release 的 7 个资产及官方
插件索引提交 `3b9b47cf4acd306ab2de63638e1aa761c82c28ad` 已逐项回读一致，v1.3.0 现为公开 Latest。

### M4-A: 官方 OpenCC 原生后端原型 (2026-08-31, 已完成)

- [x] (依赖) 以 Git 子模块引入官方 OpenCC, 固定 `ver.1.4.2` / `025f371dc76b598d77384fbdab90c937471844d8`; `opencc-upstream.properties` 记录完整上游身份, 清洁构建不依赖本地绝对路径.
- [x] (依赖/插件) 引入同版本 `opencc-v1.4.2-resources.zip`; 构建脚本与在线监视器校验 GitHub Release digest, ZIP manifest 和逐文件摘要, 设备端以单个版本化 ZIP 原子安装并校验.
- [x] (插件) 新建内部 `:opencc-native` Android Library, 使用 NDK 28.2/CMake 构建官方 OpenCC 与 Marisa, 为四 ABI 静态链接单一 `libopencc_jni.so`, 不执行上游宿主机字典/CLI 目标.
- [x] (插件) 实现薄 JNI 与 JVM 门面: 14 配置白名单, Converter 缓存, 标准 UTF-8/UTF-16 转换, emoji/非 BMP 保真, C++ 异常边界与资源修复均有设备测试；M5-A 后缓存生命周期由共享协调器提升到应用进程级.
- [x] (插件/API) Binder 服务已切换到官方后端且维持 v1/v2 契约; capabilities 新增 OpenCC 版本, commit 和资源 SHA-256, 最低宿主版本不变.
- [x] (测试) M4-A/M4-B 期间将 `android-opencc:1.2.2` 严格限制为 JVM/仪器差分基线; APK 门禁证明正式 5 APK 不含旧类库的 native/resources 或动态 C++ 运行时, M4-C 随后已将该测试依赖彻底删除.

M4-A 验收条件: 官方 1.4.2 核心和 JNI 在 `arm64-v8a` / `armeabi-v7a` / `x86_64` / `x86` 四 ABI 构建成功; 14 种转换通过 JVM 契约测试与真实 Binder 冒烟测试; 正式 APK 内不再出现旧 `ChineseConverter` 原生库, 旧 AAR 资源或 `libc++_shared.so`; 源码, 资源和运行时版本信息可相互追溯. (已满足; 证据见 `docs/engineering/opencc-1.4.2-migration.md`)

### M4-B: 兼容性, 性能与 16 KB 验收 (2026-09-01, 已完成)

- [x] (测试) M4-B 迁移窗口已完成新旧引擎差分: 14 类型基础语料一致, 11 条官方词典变化逐条固定旧值/新值与审阅原因; 旧基线随后从构建图删除, 历史值继续归档于 `docs/engineering/opencc-1.4.2-migration.md`, 官方值继续由设备测试固定.
- [x] (测试) 仪器测试覆盖空文本, 长文本, emoji, 非 BMP, 批量/链式上限, 未知类型, 同长度损坏资源, SHA-256 不匹配后恢复, 64 路并发调用; 两阶段测试以不同 PID 验证真实进程重启后复用已校验资源且不重写文件.
- [x] (测试) 旧/新引擎首次加载, 新进程冷转换, 200 次热转换, 1,024 段批量负载, 峰值 PSS 和五种 APK 体积已归档于 `docs/engineering/opencc-1.4.2-benchmark.md`; Android 15 arm64 真机上官方后端为 313.726 ms / 285.502 ms / 0.836 ms median / 42.362 ms / 31.55 MiB 增量. 冷路径低于 0.4 秒且热/批量显著改善, 当前不引入按 ABI 生成 `.ocd2` 的复杂度.
- [x] (依赖/发布) 使用 NDK 28.2 重建最终 JNI `.so`; 四 ABI 均通过 ELF `LOAD >= 0x4000` 与 RELRO 检查, debug/release 各 5 APK 通过 `zipalign -c -P 16 4`, `jniLibs.useLegacyPackaging` 已删除且 native entries 保持未压缩.
- [x] (测试) 增强后的三阶段测试已在 API 24–36 覆盖 `arm64-v8a` / `armeabi-v7a` / `x86_64` / `x86`; Android 17 / API 37 `google_apis_ps16k` x86_64 模拟器实际报告 `PAGE_SIZE=16384`, 并通过安装, 插件发现, Binder 往返, 14 类型和不同 PID 重启复用. CI 新增 API 35 `google_apis_ps16k` 门禁并在测试前硬校验页大小.

M4-B 验收条件: 差分结果均可解释并有审阅记录; 新后端在现有四 ABI/API 矩阵无行为回归; 性能和体积报告已归档; 16 KB ELF, ZIP 对齐和真实运行环境全部通过. (已满足)

### M4-C: 正式替换与 v1.2.0 发布 (2026-09-01, 已完成)

- [x] (依赖/插件) 从版本目录和应用的单元测试, instrumentation 及正式配置中删除 `com.github.brooklet:android-opencc`, 删除旧 `ChineseConverter` / `ConversionType` 引用与旧资源初始化逻辑, 将官方后端提升为唯一 `default` 引擎; 三条 Gradle 依赖图均明确返回无匹配依赖.
- [x] (发布) 补齐 OpenCC, Marisa, Darts Clone 与 RapidJSON 的许可证/NOTICE, 更新 README, 10 语言 CHANGELOG, 插件说明和本 Roadmap, 清楚标注内置 OpenCC 版本/提交, 词典摘要, 离线特性与 16 KB 支持状态; 36 个生成产物通过漂移检查.
- [x] (发布准备) 版本已提升为 `v1.2.0` / build 19; 既有发布脚本已在 `build/release/v1.2.0` 原子生成 5 个本地签名 APK, `SHA256SUMS.txt` 与 `RELEASE_NOTES.md`, 并通过 CRC32, SHA-256, 精确 ABI, APK/ELF/资源内容及签名连续性门禁. 签名证书 SHA-256 与仓库 v1.0.2 留存包一致 (`31A681FCFFFB3E428420CAE280DED89292B12A3B0F59E19B7A73E32A8AE4C213`).
- [x] (设备) 删除迁移 AAR 后重新在 API 35 `arm64-v8a`, API 28 `armeabi-v7a` 与 API 37 / 16 KB `x86_64` 环境执行服务 + restart prepare/verify 三阶段测试; 全部通过且测试包清理完成. 旧 Android 无 `getconf` 时, CI 脚本会从 `/proc/self/smaps` 的 `KernelPageSize` 安全回退探测.
- [x] (发布) `v1.2.0` 标签已固定到 `a96beae56dd42b4a419019a40d878aa5d172f638` 并推送；[GitHub Release](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/releases/tag/v1.2.0) 已作为 Latest 正式发布，上传上述 5 个已验证 APK、`SHA256SUMS.txt` 与 `RELEASE_NOTES.md`，并列出经审阅的主要词典输出变化。GitHub 回读的 7 个资产名称、大小和 SHA-256 均与本地候选一致。
- [x] (发布) 插件中心在线索引已由其远端生成工作流更新至提交 `a95d0b84eb80c51c51ef4752b0136e5483879aa9`；OpenCC 条目为 `v1.2.0` / build 19，四 ABI 兼容列表、5 个下载地址、大小和 SHA-256 均与 GitHub Release 逐项一致，图标与多语言说明固定到同一标签。

M4-C 验收条件: 正式产物仅包含官方后端；v1.2.0 的源码标签、5 个 APK、校验和、GitHub Release
与插件索引相互一致；旧宿主继续使用 v1 接口，新宿主继续使用 v2 批量/链式接口。(已满足)

### M4-D: 上游同步自动化

M4-D 使用分阶段信任模型。仓库默认 `GITHUB_TOKEN` 权限保持 `contents: read`，只有具体 job 按需提升；
`master` 按项目治理选择保持不受保护，因此后续合并控制器必须主动核验每一项条件，不能把 GitHub 的
“Merge”按钮可用、同一机器人自批或分支名称本身当作通过证据。

#### M4-D-1: 只读发现 (已完成)

- [x] (CI/依赖) `.github/workflows/opencc-upstream.yml` 每周定时及手动查询最新正式 Release；`check_upstream.py` 验证标签 commit、GitHub asset digest 和资源 manifest 后与锁定文件比较，普通 Gradle 构建保持离线。
- [x] (CI/测试) 当前 OpenCC 1.4.2 已在本地和 GitHub runner 多次重放为明确无更新、无漂移；网络/API/摘要/manifest 任一异常均失败而不是假定“无更新”。

M4-D-1 验收条件: 当前版本重放稳定、普通构建无网络依赖、发现异常失败关闭。(已满足)

#### M4-D-2: 原子升级 PR (已完成)

- [x] (CI/依赖) `update_upstream.py` 对新版本二次校验正式标签提交、GitHub 资源大小/digest、ZIP manifest 提交/来源、stored entry、逐文件 SHA-256 与 16 配置；仅在干净检出中原子更新子模块指针、锁文件和版本化资源，生成后验证或文件清单异常时回滚并失败关闭。14 个离线测试覆盖当前/更新、schema、路径逃逸、精确变更清单、回滚、工作流输出和审阅正文。
- [x] (CI/依赖) 工作流先以 `contents: read` 只读发现，再仅对已验证的新版本启动具有 `actions: write`、`contents: write` 与 `pull-requests: write` 的独立 job；它二次下载并拒绝 TOCTOU 漂移，保护已有开放 PR 中的修订，使用 lease 更新 `automation/opencc-<version>` 分支，并显式 dispatch Build/Markdown。
- [x] (CI/测试) Build integrity 同时生成并审计 debug/release 各 5 APK；升级分支执行四 ABI、固定转换语料、Binder 4 KB/16 KB、RELRO/ZIP 对齐、R8/资源/旧后端排除和 APK 字节报告。
- [x] (CI/治理) 2026-09-02 已启用仓库 “Allow GitHub Actions to create and approve pull requests”，同时保留默认 workflow permission 为只读；`master` 按维护者选择不启用 branch protection。当前生成工作流不调用 approve、merge、tag 或 release API。
- [x] (CI/在线验收) 固定受控 Release 已连续生成与清理四个 Draft PR，暴露并修复 GitHub 对高相似二进制 ZIP 的 rename 分类、受未批准旁路检查影响的 `mergeable_state=unstable` 语义，以及 `GITHUB_TOKEN` 不递归触发后续 `workflow_run` 的编排缺口。最终 [upstream run 33756829951](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33756829951) 创建 [PR #4](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/pull/4)：唯一 bot commit `8505bbe86a1d063297493a6eaeb948700ce21a0c` 的父提交精确为 `e4079964920aed7165cd21e1d38dc3a6afb8cf73`，GitHub API 回读恰为旧 ZIP removed、新 ZIP added、子模块 modified、锁文件 modified 四项。显式 [Build run 33756893128](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33756893128) 五个 job 与 [Markdown run 33756895379](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33756895379) 全绿；[existing-PR replay 33757917177](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33757917177) 保持同一 SHA/单一 commit，未重复 dispatch 或覆盖分支。较早失败 [Build run 33749862287](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33749862287) 留下开放 PR 且无合并/发布，日志定位为 16 KB Android 系统镜像的 `system_server` SIGSEGV；后续相同门禁多次通过，未缩减测试。验收后只关闭 Draft 并删除未变化 fixture 分支。

M4-D-2 验收条件: 清洁 CI 不依赖 Maven Local、开发机缓存或 `T:\\...`；新版本只产生精确白名单变更和可追溯 PR，失败不合并、不覆盖人工/机器人修订。(已由正式无更新路径与受控更新路径共同满足；首个正式新 Release 将复用同一生产路径。)

#### M4-D-3: 无人值守自动合并 (`pr-only` 部署阶段)

- [x] (CI/治理) 增加独立于 PR 生成器的 `opencc-auto-merge.yml` / `merge_upstream.py` 可信控制器；仓库变量支持 `paused` / `pr-only` / `merge`，默认并已远端固定为 `pr-only`，预留的 `release` 值在 M4-D-4 落地前明确失败关闭。任何异常保留 PR 并告警，不自动修测试、改词典预期或绕过失败。
- [x] (CI/安全) 控制器只显式 checkout 默认分支中已审计的代码且 evaluator 仅有读权限，不以写权限 checkout/执行 PR 内容；只接受同仓库、base=`master`、作者为预期 GitHub Actions Bot、head=`automation/opencc-<semver>` 且 SHA 精确匹配的开放 PR，并核对单一直接 bot commit 及锁文件/子模块/旧新资源四项 path/status 清单。保留 `workflow_run` 入口，同时由可信上游 job 记录运行水位线、等待本次精确 SHA 的两条显式运行终态，再从 `master` 显式 dispatch 控制器，避免依赖 `GITHUB_TOKEN` 被 GitHub 阻止的递归事件。
- [x] (CI/测试) 对同一 head SHA 查询显式 dispatch 的 Build integrity 与 Markdown integrity，选择最新精确 run 并要求精确 job 清单全部 `completed/success`；同时重新下载并验证最新官方 Release/ZIP，固定许可证证据不得变化，资源增长不得超过 512 KiB 或 25%。较旧成功 run、分支同名 run 或 PR 页面可合并状态均不能替代证据。
- [x] (CI/并发) 读侧和写侧都确认当前 base SHA、单一 commit parent、无冲突/请求更改/`do-not-merge` 或 `automation-pause[d]` 熔断；写 job 获得权限后重复全部门禁，合并调用绑定预期 head SHA，仅删除未变化分支。workflow 按 branch/head concurrency 串行，判定与 merge API 均为幂等设计并记录摘要。
- [x] (CI/治理) 不要求同一机器人批准自己创建的 PR；若未来引入独立 Reviewer App，其 approval 只作为额外审计信号，不能替代上述可复核门禁。51 个 OpenCC 自动化离线测试覆盖成功、paused/release 失败关闭、陈旧 base、冲突、额外路径、错误/失败 run、请求更改、熔断、许可证/体积漂移、GitHub 服务故障、SHA 绑定 merge、精确运行水位线/超时/分支移动，以及 M5 新增 API 24 minSdk job 后精确 Build 清单不漂移。
- [x] (CI/在线验收/pr-only) PR #1 的四路径失败判定 [run 33751655922](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33751655922)、PR #2 的陈旧 SHA 判定 [run 33752744261](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33752744261) 和 PR #3 的生产控制器 Draft 拒绝 [run 33754859128](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33754859128) 均保持未合并。最终 PR #4 的 Build/Markdown 终态由 upstream run 33756829951 自动识别，且不采信同 SHA 的 `pull_request/action_required` 旁路运行；它无需人工调用即创建 [controller run 33757800841](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33757800841)，控制器重新验证 PR、正式 1.4.2 基线、fixture 父提交、资源/许可证与精确 job 清单后输出 `OPENCC_AUTO_MERGE_ELIGIBLE mode=pr-only ... merged=false`，写 job 为 skipped。前后仓库策略、5 个 tag、全部 Release/Latest 与官方索引提交均未变化。
- [ ] (CI/在线验收/merge) 等首个真实正式 OpenCC 新 Release 到达后，临时把变量提升为 `merge`，完成一次生产控制器自动 squash merge、未变化分支清理和立即退回 `pr-only`；受控 fixture 被代码硬限制为 Draft + `pr-only`，不得为完成此项而写入 `master`。

M4-D-3 验收条件: 在不保护 `master` 的治理选择下，受控成功样本在 `pr-only` 可由完整可信链路自动判定 eligible 但绝不写入；首个真实正式升级在 `merge` 完成 SHA 绑定 squash merge。失败、陈旧 SHA、额外文件、冲突、熔断或服务异常样本全部保持未合并，且能一键退回 `pr-only`。当前代码、离线故障注入和远端 `pr-only` dry-run 已满足，尚待真实升级的一次 `merge` 实跑。

#### M4-D-4: 自动签名与发布

- [x] (发布/安全/预检) 建立与合并控制器隔离的 `.github/workflows/opencc-release.yml` 和 `opencc-release` GitHub Environment；仅允许 `master`、不设人工审批或等待时间。真实 Actions 预检在临时目录恢复 keystore，核对固定 keystore/证书 SHA-256，并以别名、store password 与 key password 签署一次性 JAR；不缓存或上传任何签名材料，退出时删除临时文件。
- [x] (发布/索引/预检) GitHub App 私钥仅存于 Environment secret，Client ID 存于 Environment variable；控制器固定 `actions/create-github-app-token` v3.2.0 commit，以推荐的 `client-id` 输入申请只含 `Actions: write`、只覆盖 `SuperMonster003/AutoJs6-Official-Plugins-Index` 的短期 token，确认 `plugin-index.yml` active 后由 action 自动吊销。在线 run 33709691193 全绿且未 dispatch 索引、未创建 tag/Release/commit。
- [x] (发布/安全/候选) 将已验证的无副作用入口扩展为签名候选控制器；仅接受显式 40 位 SHA 与 event/local/远端 `master` 四方一致且仓库模式仍为 `pr-only` 的手动调用。签名材料只进入单个构建步骤并在后续校验前清除；候选 artifact 精确限制为五 APK、校验和、说明与 `CANDIDATE.json`，不缓存/上传 keystore 或口令，也不创建 tag/Release/索引 dispatch。
- [x] (发布/候选门禁) 复用正式 APK 深度门禁核对精确 ABI、Manifest/applicationId/唯一权限与组件面、API AAR、R8/JNI、官方资源、唯一静态 native、ELF 16 KB/RELRO，并追加 `zipalign -P 16`、签名证书与 v1.3.0 发布基线连续性、逐 ABI 512 KiB/25% 双重体积上限、包内签名材料禁入和八文件清单；28 个 release 工具离线测试与 `actionlint` 已通过。
- [x] (CI/在线验收) [run 33722685481](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33722685481) 从当时精确远端 `master` 提交 `42e6fde7fdae5fdd9dbb76e37c09488e0bacbb2a` 完成首次真实 `candidate`。唯一 artifact `opencc-signed-candidate-v1.3.0-build20-42e6fde7fdae`（ID `9880889042`，归档 SHA-256 `6db5af151a19e9d4083fd67de77b45b8ae4c4343975d3627e471e30b1fad775e`）恰含八个普通文件；下载后重新计算的五 APK 大小/SHA-256、校验和、`CANDIDATE.json` 来源/OpenCC/签名字段全部一致，本机 `apksigner` 也回读同一证书。候选 job 全绿、无 annotation，签名清理与全部 post-step 成功，预检/索引 token job 被跳过；同提交的 [Build integrity run 33722663942](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33722663942) 五个 job 全绿。前后均只有原五个 tag，v1.3.0 Release ID `381556777` 与七资产不变，索引 `main=3b9b47cf4acd306ab2de63638e1aa761c82c28ad` 且无新 run，策略仍为 `pr-only`。
- [x] (CI/在线复验) API 35 无头模拟器连续重放证明 `Activity.hasWindowFocus()` 与单次程序化 Paste 均不是稳定的剪贴板前台代理；最终提交 `315f4825277d5a7c50cad7ff9ead76972344dd85` 在 Android 10+ 以前台恢复、按钮真实可见区域输入 tap 和最多四次有界重试执行 Paste，只接受来源/status 的最终可见结果，Copy 则保持显式写入并在恢复前台后由 ClipboardManager 回读。该用例在 API 35 真机连续 6 次及 API 28 真机通过；[Build integrity run 33741159918](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33741159918) 首次尝试仅 16 KB 模拟器在测试前因 `adb` 退出码 20 连接失败，精确重跑后构建/API 24/arm64/x86_64 4 KB/x86_64 16 KB 五项全绿且 attempt 2 零 annotation。[candidate run 33742434419](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33742434419) 随后通过同 SHA 的签名、深度 APK、清单与清理门禁，唯一 artifact `opencc-signed-candidate-v1.3.0-build20-315f4825277d`（ID `9888406464`，9,749,717 B，归档 SHA-256 `fdf19dc67c55d82156dc0bee0ae50e952495cf80088ad537768e7aa3e0a7bc93`），全部 job 零 annotation。
- [x] (发布/安全/draft 代码) 在候选在线验收后实现 policy-locked draft 控制器。当前非 `release` 模式只运行无 Environment、无 secret、无写权限的锁定报告；未来可达路径复用隔离签名候选，签名材料仍仅进入原构建步骤，提升 job 只接收同一 run 的 immutable artifact ID/digest。没有完整签名配置或任一候选门禁失败时不得降级为未签名发布。
- [x] (发布/门禁/draft 代码) `draft_release.py` 在任何 Release 写入前重新核对远端 `master`、候选 manifest/签名/五 APK 深度内容与双体积限制、同 run artifact 身份，以及显式新调度的精确 SHA Build/Markdown；Build 清单包含构建、API 24 minSdk、arm64、x86_64 4 KB 与 16 KB 五项。版本和 build 必须同时严格高于 v1.3.0 发布基线，线上 Latest/tag/七资产基线必须仍一致，任何同名 tag、正式或 draft Release 都按冲突停止。
- [x] (发布/事务/draft 代码) 唯一 `contents: write` job 只创建 `draft=true`、`prerelease=false`、`make_latest=false` 的未发布 Release，上传五 APK、`SHA256SUMS.txt` 与 `RELEASE_NOTES.md` 后按名称、大小、content type、uploader 和 GitHub SHA-256 回读；要求 Latest 不变且 draft 阶段不创建 Git ref。上传/回读失败只删除本次刚创建且仍为 draft 的 Release ID 并验证回滚，不删除 tag、不覆盖任何既有 Release，且不生成索引 token。43 个 release 工具测试与 51 个 OpenCC 自动化测试覆盖成功、冲突、漂移、权限分层及事务回滚。
- [x] (发布/在线验收/draft 锁定) [run 33742904676](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33742904676) 在上述最终精确 SHA 和 `pr-only` 模式下真实调用 `operation=draft`：仅无 Environment/secret/写权限的锁定报告成功，凭据、候选、显式 Build/Markdown dispatch 和 draft 写入四个 job 全部 skipped，artifact 与 annotation 均为 0；该 SHA 唯一 Environment deployment `6241563946` 来自前序 candidate，draft 调用未新增 deployment。前后 Release/tag/Latest 均不变，索引仍为 `3b9b47cf4acd306ab2de63638e1aa761c82c28ad` 且无新 run，仓库变量仍为 `pr-only`；这只验收锁定路径，不代表已放行实际草稿写入。
- [ ] (发布/在线验收) D2 与 D3 的 `pr-only` 在线升级 PR 验收现已完成；仍须等待首个真实正式升级通过一次 `merge` 实跑，之后才把模式临时提升为 `release`，使用真正递增的版本/build 完成一次 draft 创建、七资产回读与回滚演练，再恢复 `pr-only`。当前不得用已存在的 v1.3.0 tag 或受控 fixture 绕过严格递增门禁。
- [ ] (发布) 为纯 OpenCC 依赖升级定义确定性的版本/build 递增、十语言 changelog/迁移记录生成和兼容性分类；API、权限、applicationId、签名或许可证发生非白名单变化时自动停止并退回 `pr-only`。
- [ ] (发布/测试) 从刚合并且精确固定的 `master` commit 重建 5 个签名 APK，复跑签名连续性、四 ABI、R8、ELF/ZIP 16 KB、Binder 4 KB/16 KB、资源摘要与 APK 体积门禁；原子创建 tag、GitHub Release、`SHA256SUMS.txt` 和 release notes，并从 GitHub 回读全部资产名称/大小/SHA-256。
- [ ] (发布/索引) Release 回读一致后才显式 dispatch 插件索引更新并回读线上条目；tag/Release/索引任一步已有冲突、版本倒退或内容不一致时停止，不覆盖既有正式版本。合并由 `GITHUB_TOKEN` 产生时显式 dispatch 发布工作流，不依赖不会触发的递归 push 事件。
- [ ] (发布/治理) 先在 `release` 策略下完成受控候选/草稿与回滚演练，再启用正式 latest 发布；保留仓库变量级暂停、Release 撤回/非 latest 和索引回退手册。自动发布不阻塞 M4-E/M5 开发。

M4-D-4 验收条件: 一个允许自动发布的真实升级可从正式上游 Release 到签名 APK、GitHub Release 和插件索引全程无人值守且相互回读一致；所有故障注入均停在最后一个已验证状态，不泄露签名材料、不产生半发布。

M4-D 总体验收条件: D1/D2 建立可复现发现与升级 PR，D3 以精确机器门禁替代重复人工合并，D4 再将同样的失败关闭原则扩展到签名和公开发布。各阶段独立放权、可降级、可审计；D3/D4 是自动化增强，不阻塞 M4-E 或 M5。

### M4-E: 可选配置, 自定义词典与宿主扩展

- [ ] (API/插件/宿主) 在官方后端稳定后评估公开 `HK2SP` 与 `S2HKP` 两个现有资源配置; 先更新 opencc-api 的稳定类型列表和契约测试, 再更新宿主路由/类型声明与插件实现, 旧插件继续通过能力探测回退.
- [ ] (API/插件/宿主) 基于官方公开 `ResourceProvider` / 配置接口设计自定义词典能力, 明确资源大小, 配置白名单, 路径隔离, 校验, 生命周期和 Binder 限额; 不使用反射或旧 AAR 私有 JNI, 不接受未约束的任意文件读取.
- [ ] (宿主) Node.js 运行时支持继续作为宿主先行项: 宿主侧 `opencc` 目前为 Rhino 专属, Node.js 运行时仅有类型声明; 待宿主完成调用路由与资源边界设计后复用同一插件能力, 并更新 FAQ.

M4-E 验收条件: 每项扩展均先有 API 契约和旧实现回退测试, 再修改宿主与插件; 未发布的宿主能力不提前标记为插件现有功能.

M4 总体验收条件: M4-A 至 M4-D 全部完成后, 插件能够从官方固定 Release 可复现地构建并由自动化及时发现后续版本, 同时在四 ABI, 现有 API 矩阵和 16 KB 设备上保持可验证兼容. M4-E 为独立可选扩展, 不阻塞官方后端迁移和 v1.2.0 发布.

## M5: AutoJs6 插件与独立 App 双形态

目标是让同一个 applicationId、同一签名和同一组按 ABI 发布的 APK 同时具备两种合法入口：

- AutoJs6 继续通过现有受 `org.autojs.permission.PLUGIN` 保护的 Binder 服务发现和调用 OpenCC；
- 用户也可以从系统桌面直接启动 OpenCC App，在可视化页面中完成本地文本转换，不要求安装或启动 AutoJs6。

双形态不是复制两套引擎。UI、Binder 服务和后续其他入口必须复用同一应用层转换门面、官方资源安装器、
Converter 缓存、类型白名单和错误模型；独立 UI 不通过一次无意义的 Binder 回环调用自身服务，也不能改变
既有 AIDL 事务编号、插件 ID、`default` 变体或宿主能力探测结果。M4-E 的新增配置若尚未发布，M5 首版只展示
当前稳定的 14 种类型；未来新增类型必须通过能力数据驱动 UI，而不是硬编码假定所有后端都支持。

### M5-A: 双入口架构与最小原型 (2026-09-02, 已完成)

- [x] (插件/App) 从 `ThreeHanziCcService` 提取进程级惰性 `OpenccConversionCoordinator`；服务和 Activity 共用同一 engine/锁/类型解析/限额，原生门面、资源校验、Converter 缓存、JNI 和资源 ZIP 均没有复制。服务销毁不再关闭另一入口仍可能使用的缓存。
- [x] (App) 新增普通 `MAIN`/`LAUNCHER` `ThreeHanziCcActivity`，同时保留受插件权限保护、无界面的 `WakeActivity` 与现有服务；桌面入口不要求 `org.autojs.permission.PLUGIN`，服务与 Wake 仍由 PackageManager 仪器断言该权限。
- [x] (App/依赖) 依据 minSdk 24、实测五 APK 固定增量 28,636 B、惰性冷启动、RTL/可访问性和现有工具链选用平台 Android Views/XML；未新增 UI runtime、网络、账号、分析或动态资源依赖，决策与复核数据见 `docs/engineering/standalone-app-architecture.md`。
- [x] (测试) `OpenccDualEntryTest` 从 Launcher 和 Binder 路径转换同一组含 emoji/非 BMP 的 `S2T` 文本，核对相同输出与 OpenCC version/commit/resource SHA-256，并审计单一 Launcher、组件权限及无 `INTERNET`；CI Binder 脚本已在所有设备 job 纳入该测试。

M5-A 验收条件: 同一 debug APK 可从桌面启动并继续被插件协议发现；UI 与服务共享后端，现有 Binder 三阶段测试、五 APK 内容门禁和 16 KB 设备测试无回归。 (已满足；API 35/arm64 与 API 28/32-bit armv7 真机通过双入口测试，Android 16/API 36/x86_64/`PAGE_SIZE=16384` 通过 Launcher + Binder + restart 三阶段，debug/release 各五 APK 通过 R8/签名/资源/ELF/ZIP 门禁，证据见 `docs/engineering/standalone-app-architecture.md`)

### M5-B: 离线文本转换 UI

- [x] (App/UI) 提供来源文本、结果文本、稳定转换类型选择器和明确的“转换”动作；14 种类型使用面向用户的名称并同时显示可核对的稳定代码，不以模糊的“简/繁”二选一掩盖地区与 JP 字形差异。
- [x] (App/UI) 提供清空、复制结果、显式粘贴、交换输入/输出文本（不隐式改变转换类型）和系统分享；所有剪贴板读取与分享只能由用户动作触发，不在启动、恢复或后台阶段自动读取。
- [x] (App/UI) 长文本转换在非主线程执行，支持取消、重复点击去抖、进度/错误状态和 Activity 销毁后的安全收尾；空文本、超长文本、emoji、非 BMP、RTL 混排与资源自动恢复沿用现有边界。
- [x] (App/状态) 旋转、分屏和系统进程重建后恢复必要的编辑状态；默认不建立永久转换历史，不把输入/输出写入日志、分析、备份或网络。若未来增加历史，必须单独设计显式开关、删除和数据迁移策略。

M5-B 验收条件: 用户无需 AutoJs6 即可完成 14 种转换及复制/分享；主线程无长转换阻塞，隐私默认值为不持久化、不自动读剪贴板、完全离线。 (已满足；完整交互、取消代际、分享 Intent、状态重建和设备矩阵证据见 `docs/engineering/standalone-app-architecture.md`)

### M5-C: 双形态并发、生命周期与安全

- [x] (测试) `OpenccDualEntryLifecycleTest` 在 Activity 长文本转换期间并发 64 路 Binder 请求和 16 轮独立 engine 转换/缓存清理，随后验证后台/回前台、最后一次解绑后服务真实销毁、UI 重开及两入口交替使用；现有旋转重建和增强后的不同 PID Bundle/资源重建测试共同覆盖 Activity 与进程生命周期，未出现崩溃、串型或迟到结果污染。
- [x] (安全) `verify_apk_variants.py` 直接解析每个 debug/release APK 的二进制 `AndroidManifest.xml`，拒绝额外 Activity/alias/Service/receiver/provider、额外权限、组件权限漂移、data/share filter 和自定义任务属性；设备端 PackageManager 再核对组件全集、普通任务栈、单一 Launcher、受插件权限保护的 Wake/Service 及恶意 URI/文本 payload 不进入编辑器。Launcher 仍只声明 `MAIN`/`LAUNCHER`。
- [x] (插件/API) `opencc-api.aar` 固定 SHA-256 `5f3001e28fb4c4967b0a4faeb4547a41a679b35cbd209d272a6a79f7ba00ab45`；JVM 快照锁定五个 AIDL 签名和 1–5 事务号，设备测试直接以原始事务 1/2 重放 v1 `getInfo`/`convert`，再覆盖 v2 枚举/批量/链式调用。插件 ID/engine/`default` 变体、最低宿主、能力元数据、宿主 33 方法及旧宿主回退均未改动；UI 选择 T2S 后 Binder 显式 S2T 仍返回 S2T 结果。
- [x] (离线) 最终二进制 manifest 和 PackageManager 双重审计证明唯一请求权限仍为 `org.autojs.permission.PLUGIN`、不存在 `INTERNET`，并新增 `usesCleartextTraffic=false`；两个独立新进程分别证明打开 UI、绑定服务和读取能力均不触碰资源，首个 UI 转换可从 APK 内同版本资源修复同长度损坏副本，首个 Binder 转换可从缺失状态安装且最终只留下 SHA-256 一致的单一 ZIP，无设备端下载路径。

M5-C 验收条件: UI 与 Binder 可在同一进程生命周期内安全并发；攻击面仅增加一个无敏感参数的 Launcher Activity，插件权限边界、离线属性和资源完整性不下降。 (已满足；API 35 arm64、API 28/32-bit armv7 与 Android 16/API 36/x86_64/`PAGE_SIZE=16384` 均通过八阶段设备矩阵，debug/release 五 APK 安全门禁和详细证据见 `docs/engineering/standalone-app-architecture.md`)

### M5-D: 多语言、可访问性与设备体验 (2026-09-03, 已完成)

- [x] (App/UI) `.readme/android_strings.json` 成为 UI 文案单一来源，与 README/插件说明同由生成器维护；英语、阿拉伯语、西班牙语、法语、日语、韩语、俄语、简体中文、香港繁体和台湾繁体的 locale/key/格式参数严格同构，Manifest `localeConfig` 精确声明同一组 10 个 locale。生成链现覆盖 47 个受控产物，并明确将 JP 路径描述为汉字字形转换而非语言翻译。
- [x] (App/UI) 页面同时支持日/夜主题、LTR/RTL、170% 字体、TalkBack 标题/标签/live status/进度描述与确定焦点链；所有操作目标至少 48 dp，来源和结果可独立滚动/选择。自定义多行类型选择项避免窄屏截断，Ctrl+Enter 执行转换、Escape 取消；真实旋转到相反方向再恢复可保留 Unicode 编辑状态，320 x 480 阿拉伯语夜间手机、360 x 360 分屏和 960 x 600 `sw600dp` 平板配置均有仪器断言。
- [x] (测试) `OpenccAccessibilityLayoutTest` 固定语义、键盘流、触控尺寸、日夜色彩、RTL、字体放大、横竖屏重建、分屏与手机/平板布局；`OpenccDocumentationScreenshotTest` 提供可重放的无个人数据截图夹具。最终脚本已在 API 24/x86/4 KB 模拟器、API 28/armeabi-v7a/4 KB 真机、API 35/arm64-v8a/4 KB 真机及 API 36/x86_64/16 KB 模拟器通过；API 35 与 API 36 另在阿拉伯语、170% 字号和夜间模式运行增强用例并恢复设备状态。Actions 新增独立 minSdk 24/x86 门禁。
- [x] (文档) 10 语言 README、11 份 Android 插件说明和 FAQ 均同时说明独立 App 与 AutoJs6 插件两条路径，清楚区分 ABI 选择、直接启动和宿主内启用步骤，并明确独立使用不要求安装 AutoJs6 或授予插件权限。README 纳入 1080 x 1920 英语日间与阿拉伯语 RTL/大字体/夜间原始设备截图；PNG 参数、SHA-256、唯一引用和完整资产清单均由生成器校验。

M5-D 验收条件: 10 语言及 47 个生成物无漂移，LTR/RTL、TalkBack、大字体、旋转/分屏和手机/平板布局均有代码、测试与原始截图证据；最终 APK 的 `localeConfig`、资源与文档双路径表述均有自动门禁。 (已满足；详细证据见 `docs/engineering/standalone-app-architecture.md` 与 `docs/images/screenshots/README.md`)

### M5-E: 双形态正式发布 (2026-09-03, 已完成)

- [x] (发布/设备) 沿用 applicationId `io.github.supermonster003.autojs6.plugin.three.hanzi.cc`、原正式签名证书和五种 ABI 产物；API 24/x86、API 28/armeabi-v7a、API 35/arm64-v8a 与 API 36/x86_64/16 KB 四个环境均先安装 v1.2.0 正式资产，再以 `install-r` 原地升级签名 v1.3.0。每轮均证明 package UID 与首次安装时间不变、只新增一个 Launcher、插件服务仍可发现，并通过真实 UI Unicode 转换和原始 Binder 事务 2；没有创建冲突的“App 版/插件版”包名。
- [x] (发布/测试) 从固定提交 `0cd4c89f51e587473227a8d6e46c7f17d2455d56` 清洁重建 v1.3.0 / build 20 的五个签名 minified APK；发布脚本及 APK 门禁复核版本/CRC32/SHA-256/签名连续性、精确 ABI、唯一 JNI、官方资源、R8、Manifest/权限/locale、ELF 16 KB/RELRO 和 ZIP 16 KB 对齐。API 24 新增平台专用 release 探针，直接覆盖压缩后 Launcher UI 与原始 Binder 协议；[Build integrity run 33678517379](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33678517379) 的构建、minSdk、arm64、x86_64 4 KB 与 x86_64 16 KB 作业全部通过。
- [x] (发布/索引) 轻量标签 `v1.3.0` 精确指向上述提交；[GitHub Release](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/releases/tag/v1.3.0) 已作为非 draft / 非 prerelease 的 Latest 正式发布五个 APK、`SHA256SUMS.txt` 与 `RELEASE_NOTES.md`，GitHub 回读的 7 个资产名称、大小和 SHA-256 与本地候选逐项一致。[官方索引生成 run 33680171383](https://github.com/SuperMonster003/AutoJs6-Official-Plugins-Index/actions/runs/33680171383) 随后更新提交 `3b9b47cf4acd306ab2de63638e1aa761c82c28ad`；线上 OpenCC 条目为 v1.3.0 / build 20，五个下载地址、大小、摘要及固定到同一标签的图标/十语言说明均已回读通过。

M5 总体验收条件: 用户安装同一个正式 APK 后，既可从桌面使用完整离线转换 UI，也可由 AutoJs6 通过原协议调用；两种模式共享官方固定后端且互不破坏，升级、签名、隐私、权限、可访问性、四 ABI 与 16 KB 兼容均有自动化和设备证据。 (已满足；正式产物与完整证据见 `docs/engineering/standalone-app-architecture.md`)

## M6: 独立 App UI 重设计与设置体系 (2026-09-04, 开发完成, 待设备矩阵与发布)

目标是消除 M5 首版 UI 的割裂感, 以统一的 Material 3 设计语言重塑独立 App 全部页面, 并补齐完整的设置体系. 本节的权限与组件结论部分取代 M5-A/M5-C 中 "无 `INTERNET`" 与组件清单的历史记录; M5 段落按当时事实保留, 不再回改. 设计决策与验证证据详见 `docs/engineering/standalone-app-architecture.md` 的 M6 章节.

- [x] (App/UI) 引入 AppCompat 1.7.1 + Material Components 1.13.0, 全局 `Theme.ThreeHanziCc` (Material3 DayNight, NoActionBar) 与品牌主题色 #005EA8 (日) / #9CCAFF (夜); 新页面由程序化 UI 组件库 (`ui/` 包: UiKit, SystemBarInsets, Rows, AppScaffold, Cards, Buttons, Dialogs, Feedback) 统一构建, 主页面保留 XML 布局并接入同一调色板与系统栏处理.
- [x] (App/UI) 主页面重设计: 页内标题区 + 右上角三点菜单进入设置; 新增反向转换按钮 (14 种类型完整双向映射) 与 "记住上次转换类型" (默认开启, 可在设置关闭); 根节点结构, 无障碍语义 (labelFor/标题/live status), 键盘流与既有仪器契约全部保持.
- [x] (App) 新增 `AppSettingsActivity` / `AboutActivity` / `ReleaseHistoryActivity` 三个内部页面, 全部 `exported=false`, 零 intent-filter, 以 `parentActivityName` 构成返回链; 设置项含 语言 (跟随 AutoJs6 / 跟随系统 / 10 语言) / 暗色模式 (跟随 AutoJs6 / 跟随系统 / 亮 / 暗) / 主题色 (跟随 AutoJs6 / 品牌色 / 4 备选 / 自定义 RGB) / 记住转换类型 / 检查更新 / 自动检查更新 / 管理已忽略更新 / 版本历史 / 关于应用与开发者. 外观三项默认跟随 AutoJs6, 通过只读 ContentProvider 契约读取宿主设置; 宿主不可用时保留跟随意图, 主题色回退 `#FFDEAD`, 语言/日夜回退系统. 设置保存采用单调 revision, 前台 Activity 在 `onResume` 侦测变化后请求一次 `recreate`.
- [x] (App/网络) 更新检查基于 `HttpURLConnection` + `org.json` 访问 GitHub Releases 公开接口: 手动检查显式反馈, 自动检查 12 小时节流且网络失败静默; 支持忽略指定版本与忽略管理; 无遥测, 无统计, 转换文本永不上传. Manifest 权限面固定为恰好 3 项: `org.autojs.permission.PLUGIN`, `android.permission.INTERNET` 与 androidx.core 在 targetSdk >= 33 自动注入的自有 signature 权限 `<applicationId>.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (不向任何外部应用授予能力); receiver/provider 保持为零 (androidx.startup 与 profileinstaller 组件经 `tools:node="remove"` 移除).
- [x] (发布/多语言) `.readme/android_strings.json` 扩展至 113 键 x 10 语言, 覆盖全部新页面文案; 生成器 `--check` 全绿, 47 个受控产物无漂移, `localeConfig` 与应用内语言选择器的内置语言列表一致.
- [x] (测试) 门禁重塑: `verify_apk_variants.py` 升级为 5 Activity 清单, 3 权限精确集合与内部 Activity 属性白名单 (拒绝 exported/intent-filter/权限/任务属性漂移), 13 个 APK 脚本测试与 5 个多语言产物测试通过; `OpenccDualEntryTest` 与 API 24 release 探针同步适配并编译通过. 本地验证: `assembleDebug` / `assembleDebugAndroidTest` / `testDebugUnitTest` / `lintDebug` (0 error) / `assembleRelease` (R8) 全绿, debug 与 release 各 5 个真实 APK 全部通过 `verify_apk_variants.py` (APK_OK x10, opencc=1.4.2, ELF 对齐 0x4000).
- [ ] (测试) 补充 M6 专项回归: 三个内部页面的启动/返回与 minified release 可达性, 语言/日夜/自定义主题切换和重建后状态, 宿主缺失/禁用/旧契约的回退及恢复跟随, 14 类型反向映射与记忆开关, 更新比较/取消/失败/12 小时节流/忽略管理. 已补充更新版本比较的六项 JVM 回归, 覆盖数字预发布标识, 发布优先级及无效输入; 其余设置/更新/主题专项仍待完成, release 探针只实际打开主页面; 权限/组件检查通过不能替代新功能验收.
- [ ] (测试) 在设备矩阵 (含 API 24 minified-release 运行时门禁, arm32/arm64/x86/x86_64, 双入口/无障碍/生命周期仪器与 16 KB 环境) 复跑全部仪器测试, 留存本次 M6 源码对应的运行证据.
- [ ] (发布/工程) 处理候选发布体积门禁: 2026-09-10 本地五个 release APK 相比 v1.3.0 各增加约 2.23 MB, 全部超过 `prepare_candidate.py` 的 512 KiB / 25% 双上限. 先审阅依赖/DEX/资源增量并决定功能版本发布方案; 若保留增量, 完成功能版本验收与正式发布后再以真实发布资产更新自动依赖升级基线, 不把未发布产物冒充基线或直接放宽门禁. 逐 ABI 数据见架构文档复核记录.
- [ ] (发布/文档) 更新 `.readme/lang_*.json` 中“不申请网络权限/仅插件权限”的旧说明并再生成十语言 README; 明确更新检查默认开启、可关闭、12 小时节流及转换文本不上传. 提升版本号/build, 更新十语言 CHANGELOG, 评估 README 截图更新; 当前仍为 v1.3.0 / build 20, 不满足 draft 严格递增条件.
- [ ] (发布) 上述验收完成后发布下一个正式版本, 回读五 APK、签名/摘要、Release 与官方插件索引的一致性, 再完成 M6 收尾.

M6 验收条件: 独立 App 全部页面共享同一设计语言与主题系统; 设置体系完整可用且生效机制可预期; 权限/组件面精确受控并有脚本与设备双重门禁; 设备矩阵复跑与正式发布完成后勾选收尾项.

### 当前推进判断 (2026-09-10)

结论: 具备继续开发和验证的条件, 优先推进 M6 专项测试与设备验收; 当前不具备直接发布 M6 或开启无人值守发布的条件.

| 工作线 | 当前可推进内容 | 尚需满足的条件 |
|---|---|---|
| M6 | 专项回归、设备矩阵、体积归因与文档/版本收尾 | 候选体积门禁、M6 设备证据和正式发布物料尚未闭环 |
| M4-D-3 | 保持 `pr-only` 监视与可信判定 | 本次在线检查仍为正式 `ver.1.4.2`; 等真实新 Release 后才能按既定计划完成一次 `merge` 实跑 |
| M4-D-4 | 继续实现确定性版本/changelog 规则、正式发布与索引事务、回滚手册及离线测试 | 实际 draft/latest 放权仍依赖真实升级 merge 验收、递增版本和全部候选门禁; 不因本地构建通过而升阶 |
| M4-E | 可开始 `HK2SP` / `S2HKP` 契约评估和旧实现回退设计 | 必须先协调 opencc-api 与宿主; 自定义词典和 Node.js 支持保留各自边界设计/宿主先行条件 |
| M3 | 核对宿主扩展合入与发布版本 | 本插件仓库的测试不能单独证明宿主用户侧已获得 v2 优化, 继续保留待宿主发布状态 |

本次本地复核通过 120 项 Python 测试、JVM 测试任务 (3 个既有用例, 复用通过结果)、debug/test/release 构建、Lint (0 error / 57 warnings)、
10 个 APK 内容门禁及 47 个文档产物检查. `check_upstream.py` 在线返回 `OPENCC_UPSTREAM_CURRENT`;
远端策略仍为 `pr-only`. 远端最新 [Build integrity](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33762234396)
与 [Markdown integrity](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Hanzi-CC/actions/runs/33762234389)
均对应 M6 之前的 `b0d0aa25701e2be1c3972c801787b16e72d85e39`, 不能充当本次 M6 的远端设备证据.
本机可发现 5 台 API 28/31/33/35 真机及 API 24/16 KB AVD 配置; 本轮只读盘点, 未执行设备安装或仪器测试.


## M7: AutoJs6 插件工具 opencc_convert (2026-10-16, 开发完成, 待发布)

MCP Server 路线图 P12 (插件自描述工具契约, 决策 D29 - D36, 发布门 D43) 的 OpenCC 试点: 本插件新增实现宿主 `plugin-api/plugin-tool-api` (契约 v1) 的服务, AutoJs6 6.8.0 汇总其目录后, 以 `opencc_convert` 供 MCP Server, Agent 与脚本 API `plugins.tools` 调用. 维护者 2026-10-16 选定: 只声明一个工具 (可选配置写在 schema 的 enum 中, 不另设列出配置的工具); `config` 接受与宿主 `opencc` 模块相同的 32 个名称 (14 个原生配置, `s2twi` / `twi2s` 两个别名, 16 个组合), 默认 `s2t`; 每次转换单段 `text`, 上限 16384 个字符 (码点).

- [x] (插件/API) `libs/plugin-tool-api.aar` 取自宿主 `d993f9bf2` 的 `:plugin-api:plugin-tool-api:assembleRelease`, APK 门禁固定 SHA-256 `bb9f79ba1b8a0c1bdee79acd856156c9a88448e4cd35d225daa0c2826463babd`; `PluginInfo` 能力新增 `pluginToolContractVersion = 1`. 最低宿主不变 (旧宿主不发现新服务, 原 OpenCC 协议不受影响).
- [x] (插件) `ThreeHanziCcToolService` (action `org.autojs.plugin.TOOL_PROVIDER`, 无 category, exported 且受 `org.autojs.permission.PLUGIN` 保护): 目录 `OpenccToolCatalog` (短名 `opencc`, 工具 `convert`, 英文标题与说明, 输入 schema 为封闭对象 `text` (maxLength 16384) 与 `config` (32 个 enum, 默认 `s2t`), 输出 schema `{text, config}`, risk readonly, 时限 10 s, 并发 4); `OpenccToolConfigs` 为 32 个名称到原生配置链的表 (照搬宿主 `OpenccConversionPlan`); 调用在单个工作线程上经 `OpenccConversionCoordinator.convertSteps` 执行, 并发调用排队而不报忙; 结果 `{text, config}`, 摘要文字为转换结果; 参数不合规, 未知工具, 契约版本不支持时立即拒绝 (INVALID_ARGUMENTS / UNKNOWN_TOOL / UNSUPPORTED_CONTRACT_VERSION); 排队中的调用可被取消, 已开始的转换为毫秒级不中断.
- [x] (测试) JVM `OpenccToolCatalogTest` 4 项 (32 个名称与宿主顺序一致, 每条链的起止与名称一致, 默认值, 未知配置与码点计数的长度上限, 目录符合契约的命名, 大小与字段, JSON 转义), `PluginRuntimeInfoTest` 补能力字段, 共 31 项 JVM 测试通过; APK 门禁新增工具服务的清单与 DEX 检查及 AAR 固定, `scripts/ci/tests` 26 项通过; lint 0 error / 80 warnings (新增文件无警告); debug 与 signed release 各 5 个 APK 通过 APK 门禁 (16 KB 对齐, 资源, R8).
- [x] (测试/设备) 新增 `scripts/ci/verify_plugin_tool_pilot.py` (安装, 插件 `ThreeHanziCcToolServiceTest`, 宿主 `OpenccPluginToolRoundTripTest`, 只输出每步结果与计数). 2026-10-16 只读模拟器 AVD_API_30 (API 30, x86_64): debug 包 6/6 步通过, 插件 `ThreeHanziCcToolServiceTest` 3/3 (经 AIDL Proxy/Parcel 的发现, 能力, 目录, 原生 / 别名 / 组合转换, 五类拒绝), 宿主 `OpenccPluginToolRoundTripTest` 2/2 (`plugins.tools` 下 32 个 config 的结果与宿主 `opencc.convert` 逐个一致, 信任为 official, 宿主 schema 拒绝未知 config 与超长文本; MCP 会话只凭 `plugin_tools` 令牌即可列出并调用, `s2twi` 把 "鼠标和打印机" 转为 "滑鼠和印表機"); signed release x86_64 包上宿主往返 2/2 通过 (插件自身的 debug 测试包不能对 minified release 运行, 属预期).
- [x] (文档) 十语言 changelog v2.1.0 与 README 特性列表; 宿主协议文档的目录示例改为本插件的真实目录.
- [ ] (发布) 2.1.0 签名发布与官方索引登记 (等待维护者指示).

## 边界 (非目标)

- 不做中文与日文之间的翻译: JP 相关转换仅处理汉字字形 (繁体旧字体与日文新字体), 不涉及语言翻译.
- M5 的独立界面只提供本地文本转换，不扩展为云同步、账号系统、在线翻译、富文本编辑器或任意第三方无权限调用接口；Binder 服务仍只接受 AutoJs6 插件权限保护的调用。
- 不自定义宿主 API 形态: `opencc` 全局对象的方法集与组合逻辑由 AutoJs6 宿主定义, 插件侧忠实提供 14 种核心转换. M7 的插件工具 `opencc_convert` 照搬宿主的 32 个名称 (含别名与组合), 宿主 `OpenccConversionPlan` 仍是来源, 两者由宿主往返测试逐个对照.
- 转换不依赖网络: 转换始终基于内置词典在设备本地完成, 输入与输出文本永不上传. 自 M6 起, 独立 App 仅为 "检查更新" 访问 GitHub Releases 公开接口 (自动检查可关闭且 12 小时节流), 不引入遥测, 统计或其他任何网络行为; Binder 插件路径不使用网络.

### 2026-09-13: M6 功能候选版本收口

本地正式标签与发行记录的最新版本仍为 v1.3.0. 本轮尚未发布的 1.3.1/1.3.2 规范化条目已合并为 1.4.0 功能候选, 十语言 changelog 补齐 M6 界面/设置/更新能力. 当前实际发布基线仍取 v1.3.0, 不以未发布候选更新体积基线. 更新版本比较已修复 rc.10 与 rc.2 的数字顺序, 并加入六项 JVM 回归. 本条不宣称 M6 设备矩阵或最终发行已完成.


### 2026-09-29: 可选启动器图标

- [x] 设置提供自适应亮色, 自适应暗色 (默认), 自动和透明背景四种模式; 保留原图案, 原品牌图标与应用内引用保持独立.
- [x] 四个稳定 alias 共用原 Activity, 切换不终止进程, 更新可变快捷方式归属并保留原 Intent, 失败时恢复旧模式. 自动与透明模式的启动器限制在选择项中说明.
- [x] 十语言设置与用户文档同步, 次版本按新增功能递增为 1.5.0.
- [x] 验证: 图标生成器17个产物, 十语言文档47个产物check, 4项Python资源测试, 18项JVM测试, debug/androidTest组装与lint通过 (0 error, 57 warnings). signed release collection完成5个ABI包及16 KB对齐检查. API 24与API 37 AVD各4项LauncherIconSelectionTest/LauncherIconResourceTest通过, 覆盖四选项UI与首行可见, 唯一入口, 进程存活, 页面重建, API 25+动态快捷方式归属, Auto独立资源ID及原品牌图标保持; finally恢复原alias状态. 不改变OpenCC原生后端或转换行为.


### 2026-09-29: 统一设置与自动图标默认值

- [x] 按统一顺序与尺寸实现平面分组设置, 居中圆角确认对话框, 中性背景和公共 HCT 主题角色.
- [x] 主题选择采用16色预设, 单字段 HEX/RGB 和局部实际控件预览; 取消不保存. 单选设置仅确定后应用.
- [x] Auto 为新安装默认值; 包更新时修复混合组件状态并保留唯一显式旧选择, 包括可变快捷方式归属修复.
- [x] 宿主外观读取迁至后台缓存, 有效字段变化才刷新, 活跃编辑不被异步回复打断.
- [ ] 本轮最终构建, 升级, UI 与设备矩阵证据待验收汇总.
