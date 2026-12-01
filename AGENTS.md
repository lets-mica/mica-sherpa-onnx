# AGENTS.md

本文件面向在本仓库工作的 AI 编码代理与协作者，说明项目性质、不可违反的约束与操作流程。

## 项目是什么

`mica-sherpa-onnx` 把 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 的 Java 绑定（`sherpa-onnx/java-api`）与 6 个平台的预编译 native 库，打包成**单个 fat jar**，通过 Central Portal 发布到 Maven Central。

```
mica-sherpa-onnx-<ver>.jar   约 57 MB
├── com/k2fsa/sherpa/onnx/**            # Java API（上游原样收录）
└── sherpa-onnx/native/{platform}/**    # 6 平台 native 库
```

Maven 坐标：`net.dreamlu:mica-sherpa-onnx`

当前版本：**2.0.3**（对应上游 tag `v2.0.3`，Java 源码 109 个文件）。

## 最重要的不变量

**`src/main/java/com/k2fsa/sherpa/onnx/` 是上游某个 release tag 的 java-api 的逐字节镜像。**

- 不要手工编辑该目录下的任何文件。
- 不要"顺手修 bug"或"统一代码风格"——上游的怪癖（例如 `OnlineCtcFstDecoderConfig.getMaxActive()` 返回 `float` 而离线版返回 `int`）属于上游，不是本项目的缺陷。
- 该不变量必须可验证：任何时候都应能通过哈希比对确认与上游某个 tag 完全一致。

原因是 `native` 方法只有在名称与签名和 native 库完全匹配时才能链接。任何本地改动都会在下次同步时被覆盖，且可能悄悄破坏 JNI 约定。

### 怎么验证「逐字节一致」

比对前**必须统一换行符**（Windows 检出的 CRLF 会让所有文件看起来都变了）：

```bash
# 上游按 tag 导出
git -C /e/codes/open/sherpa-onnx archive v2.0.3 sherpa-onnx/java-api/src/main/java | tar -x -C /tmp/up

UP=/tmp/up/sherpa-onnx/java-api/src/main/java/com/k2fsa/sherpa/onnx
LOC=/e/codes/gitee/mica-sherpa-onnx/src/main/java/com/k2fsa/sherpa/onnx
for f in $(ls "$UP"); do
  diff -q <(tr -d '\r' < "$UP/$f") <(tr -d '\r' < "$LOC/$f") || echo "DIFF: $f"
done
```

无输出即逐字节一致。仓库内文件一律 LF。

## 版本号规则

`gradle.properties` 的 `version` **必须**与上游 release tag 严格一致（上游 `v2.0.3` → `version=2.0.3`）。

`build.gradle.kts` 用它拼接 native jar 下载地址：

```
https://github.com/k2-fsa/sherpa-onnx/releases/download/v${version}/sherpa-onnx-native-lib-${platform}-${version}.jar
```

版本号写错 → 下载 404。支持的平台固定为：
`linux-x64`、`linux-aarch64`、`win-x64`、`win-arm64`、`osx-x64`、`osx-aarch64`

## 构建与验证

> **本机环境（已实测）**：Git Bash 具备完整 coreutils（`ls`/`tail`/`sed`/`uname`/`xargs`/`awk`/`grep`/`find`）与 `python`；
> **唯一缺失的是 `strings`**——查二进制里的符号请用 `grep -a`。
>
> 调用 Gradle 用 `cmd //c "gradlew.bat ..."`（Git Bash 里直接跑 `gradlew.bat` 即可，输出正常回显）；
> 用 PowerShell 调 `gradlew.bat` 时 stdout 常不回显，需重定向到文件再读。

```bash
# 编译
cmd //c "gradlew.bat compileJava --console=plain"

# 完整打包（下载 6 平台 native jar，约 57 MB）
cmd //c "gradlew.bat build --console=plain"

# 发布
cmd //c "gradlew.bat publishAllPublicationsToCentralPortal --console=plain"
```

### 强制重编（验证源码改动时必用）

`gradle.properties` 开启了 `org.gradle.caching=true`，改动源码后直接 `compileJava` 可能输出
`UP-TO-DATE` 或 `FROM-CACHE` 并显示 `BUILD SUCCESSFUL`——**这不代表新代码被编译过**。

```bash
cmd //c "gradlew.bat clean compileJava --no-build-cache --rerun-tasks --console=plain"
```

必须看到 `> Task :compileJava`（无后缀）才算真正编译。

### 三层验证

| 层 | 手段 | 验证目标 |
|---|---|---|
| 1 | 强制重编 | Java 源码自洽 |
| 2 | `build` | native jar 可下载、fat jar 组装正确 |
| 3 | JNI 冒烟测试 | **Java 声明与 native 实现真的对得上** |

第 3 层不可省略，它是唯一能暴露 `UnsatisfiedLinkError` 的手段：

```bash
mkdir -p build/_smoke
cp <skill>/assets/SmokeTest.java build/_smoke/
java -cp "build/libs/mica-sherpa-onnx-<ver>.jar" build/_smoke/SmokeTest.java <ver>
```

期望 native 库自报版本等于 `<ver>`，并输出 `ALL CHECKS PASSED`。

冒烟模板**版本无关**（期望版本由命令行参数传入），不要往里硬编码某版本特有的 getter。
版本专属的 API 校验**内联在会话里另写**——特别是新加的 `native` 方法，要真正调用一次：

```java
// 新增 native 方法的链接校验：构造失败要抛 IllegalArgumentException，
// 而不是 UnsatisfiedLinkError——后者说明 Java 声明比 native 库新
try {
    new ForcedAligner(config);
    fail("应当失败");
} catch (IllegalArgumentException e) {
    /* 符号解析成功，native 真的跑起来了 */
}
```

## 同步上游新版本

完整流程见用户级 skill `sherpa-onnx-sync`（`C:\Users\L.cm\.workbuddy\skills\sherpa-onnx-sync\`，本机可用、不入库），
内含 `scripts/sync_java_api.py`、`assets/SmokeTest.java`、`references/version-matrix.md`。

要点：

1. **先确认 tag 对齐**（最关键的一步）：在上游克隆里执行
   `git diff --stat vX.Y.Z..HEAD -- sherpa-onnx/java-api/`
   - 为空 → 可用当前 HEAD 同步
   - 非空 → **必须** `git checkout vX.Y.Z`，否则源码会领先 native 库，运行时崩

   **实测实例（2026-12-01 同步 2.0.3）**：上游克隆在 `v2.0.3-59-g97b519ab`，
   `v2.0.3..HEAD` 的 java-api 差异为 `OfflineModelConfig.java`（新增 `w2vBertCtc` 字段）
   与 `OfflineW2vBertCtcModelConfig.java`（新文件）。
   这两个在 v2.0.3 的 native 库里**没有对应符号**
   （`grep -a "Java_com_k2fsa_sherpa_onnx_OfflineW2vBertCtc" sherpa-onnx-jni.dll` 无输出）——
   按 HEAD 同步的话，用户会拿到"能编译、但 native 静默忽略"的 API。

2. 比对本地与上游（比对前统一把 `\r\n` 归一化为 `\n`）

3. 只复制新增/修改的文件，不整目录覆盖

4. 改 `gradle.properties` 版本号

5. 跑三层验证

6. 更新 `README.md`（版本对照表 + 变更表）、skill 的 `references/version-matrix.md` 与 `.workbuddy/memory/`

> **skill 脚本的一个坑**：`sync_java_api.py` 比对的是上游**工作区**（即 HEAD），不是 tag。
> 跑它之前必须先在上游克隆里 `git checkout vX.Y.Z`，否则它会把 HEAD-only 的差异报成"待同步"。

## 破坏性变更的记录义务

只要出现 `public` 签名变化，就必须同时更新：

1. `README.md` 的「版本对照」表
2. `README.md` 的「升级到 X 的破坏性变更」表（迁移写法需给出可运行示例）
3. 提交信息正文列出 breaking changes

**特别注意「静默失效」型变更**：被标 `@Deprecated` 但保留了 API 的配置项（如 v2.0.0 的 `dataDir` / `setDataDir()`）在运行时**被直接忽略**。用户升级后不会收到异常，只会得到错误结果。这类必须在 README 里显式警告。

反过来，**「新增了但 native 不支持」的 API 也是静默失效**：Java 侧编译通过、运行时不报错，
但配置被 native 忽略。这正是必须按 tag 对齐的原因。

## 代码与提交约定

- 源码编码 UTF-8，换行 LF。
- 通过 `-Xlint:-removal` 屏蔽上游 `finalize()` 带来的 Java 18+ 移除警告——这是有意为之，不要删。
- javadoc 用 `-Xdoclint:none`，因为上游有大量无注释的 native 声明；Maven Central 要求 javadoc jar，但放开严格检查是必要的妥协。
- 提交信息使用 Conventional Commits：

```
chore(version): 同步 2.0.3
chore(build): 2.0.4
feat(config): 增加离线解码器配置及相关功能支持
docs(readme): add status badges and update gradle wrapper
```

## 禁止事项

- 禁止手工修改 `src/main/java/com/k2fsa/sherpa/onnx/` 下的上游源码。
- 禁止在上游 java-api 已领先 release tag 时按 HEAD 同步——必须 checkout 对应的 tag。
- 禁止在仓库内提交 GPG 私钥、Central Portal 凭据——这些只放在 `~/.gradle/gradle.properties`。
- 禁止修改 `nativePlatforms` 而不同步调整 README 的「特性」一节。
- 禁止在 JNI 冒烟测试未通过的情况下发布。
