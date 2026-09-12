# Mobile Android 打包流程（Capacitor 8）

> 适用目录：`mobile/`（Capacitor + React + Vite 移动端工程）
> 最后验证：2026-09-12，`BUILD SUCCESSFUL`，产物 4.6 MB

---

## 1. 环境要求

| 组件 | 要求 | 本机实际 |
| :--- | :--- | :--- |
| Node.js | ≥ 20 | v24.18.0 |
| npm | 任意 | 11.16.0 |
| **JDK** | **21（硬性）** | `D:\vscode\hwtest\tools\jdk-21.0.12.1+1`（Temurin 21.0.12.1+1） |
| Android SDK | platform 36 + build-tools | `D:\android-sdk` |

### ⚠️ 最关键的坑：Capacitor 8 必须 JDK 21

`@capacitor/android@8.5.2` 在 `node_modules/@capacitor/android/capacitor/build.gradle:66` 写死了：

```groovy
compileOptions {
    sourceCompatibility JavaVersion.VERSION_21
    targetCompatibility JavaVersion.VERSION_21
}
```

用 JDK 17 编译会直接失败：

```
> Task :capacitor-android:compileDebugJavaWithJavac FAILED
错误: 无效的源发行版：21
```

**注意与 Flutter 的区别**：Flutter（AGP 8.x/9.x）要 JDK 17 即可，Capacitor 8 要 JDK 21，两者不能想当然等同。

### 解决方案：工程内指定 JDK，不动全局

`mobile/android/gradle.properties` 已固化（第 16 行）：

```properties
org.gradle.java.home=D:/vscode/hwtest/tools/jdk-21.0.12.1+1
```

`org.gradle.java.home` 优先级高于 `JAVA_HOME`，所以：

- 机器级 `JAVA_HOME` 保持 **JDK 17** 即可（Flutter 工程需要），互不干扰
- **打包前无需手动 export 任何变量**，直接跑 gradlew 就会用 JDK 21

> 该路径指向 `hwtest/tools/`，若该目录被移动，需同步更新这一行。

---

## 2. 环境变量现状（机器级，已配置）

| 变量 | 值 | 用途 |
| :--- | :--- | :--- |
| `JAVA_HOME` | `D:\vscode\hwtest\tools\jdk-17.0.20.1+1` | Flutter / 通用 |
| `ANDROID_HOME` | `D:\android-sdk` | Gradle 自动定位 SDK |
| `ANDROID_SDK_ROOT` | `D:\android-sdk` | 同上（兼容旧工具） |

因为 `ANDROID_HOME` 已全局可用，**本工程不需要 `local.properties`**（Capacitor 生成的 `android/` 下也确实没有这个文件），仓库里的 `.gitignore` 也把它忽略了。

---

## 3. 完整打包流程（三步）

```bash
cd D:/vscode/golang-im/golang-im-neo-system/mobile

# 1. 前端构建（tsc 类型检查 + vite 打包）→ 产出 dist/
npm run build

# 2. 同步 Web 资源到 Android 工程
#    把 dist/ 拷进 android/app/src/main/assets/public/，并更新插件清单
npx cap sync

# 3. Gradle 打包 APK
cd android
./gradlew assembleDebug
```

`npm run build` 等价于 `tsc && vite build`，也可以用聚合脚本：

```bash
npm run cap:sync    # = npm run build && npx cap sync
```

### 产物位置

```
mobile/android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 4. 版本信息（当前）

| 项 | 值 |
| :--- | :--- |
| applicationId | `com.neo.golangim` |
| versionCode / versionName | `1` / `1.0` |
| minSdk / targetSdk / compileSdk | 24 / 36 / 36 |
| AGP | 8.13.0 |
| Gradle | 8.14.3 |
| Capacitor CLI / Android | 8.5.2 |

---

## 5. Release 包说明

**当前仓库没有 keystore**，`android/app/build.gradle` 的 `release` 块也未配置 `signingConfig`，因此**只能出 debug 包**。

如需 release 包，需先补：

1. 生成 keystore：
   ```bash
   keytool -genkey -v -keystore mobile/android/neo-release.jks \
     -keyalg RSA -keysize 2048 -validity 10000 -alias neo
   ```
2. 在 `android/app/build.gradle` 的 `signingConfigs` 中引用，并让 `buildTypes.release` 指向它
3. keystore 与密码**不要入库**（`android/.gitignore` 里 `*.jks` 默认是注释状态，需自行确认）

---

## 6. 常见错误对照表

| 报错 | 原因 | 处理 |
| :--- | :--- | :--- |
| `错误: 无效的源发行版：21` | Gradle 在用 JDK < 21 | 确认 `android/gradle.properties` 的 `org.gradle.java.home` 行存在且路径有效 |
| `Gradle requires JVM 17 or later to run` | 机器级 `JAVA_HOME` 指向 Java 8 | 已被 `org.gradle.java.home` 覆盖；若手搓 gradlew 则需先改 `JAVA_HOME` |
| `No cached version available for offline mode` | 加了 `--offline` 但依赖没缓存全 | **首次构建不要加 `--offline`**，联网拉 `resourceinspection-annotation` 等依赖 |
| `SDK location not found` | `ANDROID_HOME` 丢失且无 `local.properties` | 设置 `ANDROID_HOME=D:\android-sdk` |
| 依赖下载超时 | 全局 Gradle 代理未生效 | 见下节「代理」 |

---

## 7. 代理与镜像

Gradle 的代理配置在**全局** `C:\Users\Yorha\.gradle\gradle.properties`：

```properties
systemProp.http.proxyHost=127.0.0.1
systemProp.http.proxyPort=10808
systemProp.https.proxyHost=127.0.0.1
systemProp.https.proxyPort=10808
systemProp.http.nonProxyHosts=localhost|127.0.0.1
```

代理端口变动时需同步此文件，否则依赖下载会失败。

**下载 JDK / 大文件时优先用国内镜像**。实测对比（同一条 195 MB 的 JDK 21）：

- 清华 Adoptium 镜像直连：**5.6 MB/s**（33 秒下完）
- GitHub Releases 走代理：**0 B/s**（不通）

```bash
# 清华镜像（推荐）
https://mirrors.tuna.tsinghua.edu.cn/Adoptium/21/jdk/x64/windows/OpenJDK21U-jdk_x64_windows_hotspot_21.0.12.1_1.zip
```

---

## 8. 产物校验（强烈建议）

Gradle 增量构建时，`assembleDebug` 可能只花 **2 秒**就跑完。这不代表出错，但**必须校验新代码真的进包了**——对比 APK 内 JS bundle 与 `dist/` 的 SHA256：

```bash
# 1) 取 dist 里产物的 hash（后 8 位即可）
BUNDLE=$(ls mobile/dist/assets/index-*.js | head -1)
sha256sum "$BUNDLE"

# 2) 解出 APK 内的同名文件再比对
mkdir -p /tmp/apkchk && cd /tmp/apkchk
unzip -o -q mobile/android/app/build/outputs/apk/debug/app-debug.apk \
  "assets/public/assets/$(basename $BUNDLE)"
sha256sum "assets/public/assets/$(basename $BUNDLE)"
```

两者一致方可确认产物新鲜。`vite build` 每次输出带内容哈希的文件名（如 `index-DHBBgv03.js`），所以**文件名变化本身就是一次粗校验**。

---

## 9. 安装到设备

```bash
ADB=D:/vscode/hwtest/tools/platform-tools/adb.exe
$ADB devices                              # 确认设备在线
$ADB install -r mobile/android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 10. 触发重新 `cap sync` 的时机

以下改动**必须**重跑 `npx cap sync`（否则产物还是旧资源）：

- 任何 `src/` 下的前端代码改动
- `capacitor.config.ts` 改动
- 增删 Capacitor 插件（需先 `npm install`）

仅改原生代码（`android/app/src/main/java/`、`AndroidManifest.xml`）时，直接跑 gradlew 即可。

> `android/.gitignore` 已忽略 `app/src/main/assets/public`（同步产物）与 `build/`（构建产物），这些目录不进版本库。
