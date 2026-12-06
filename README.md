# SDW Stem Plugin（NeuralMix 分轨过渡插件）

独立插件 APK，为 SDW 音乐播放器提供 djay NeuralMix 式的 4-stem 分轨过渡能力。
**主应用零体积增加** —— 模型与推理运行时全部在本插件内 / 按需下载。

- 当前版本：**0.11.3**（versionCode 14）
- 包名：`com.sdw.stem.plugin`
- ABI：arm64-v8a only · minSdk 24 / targetSdk 35
- 发布包：`dist/SDWStemPlugin_0.11.3_release_r8.apk`（R8 混淆压缩，debug 密钥签名，可直装 / 覆盖装）

> 本仓库只维护 README 与发布 APK，插件源码不入库。

## 它做什么

宿主（SDW 音乐播放器）通过 AIDL 绑定本插件，在 DJ 过渡时对曲目做 4 轨分离：
`vocals`（人声）/ `drums` / `bass` / `other`。分离结果落盘缓存，过渡时按帧读取对应轨做交叉淡化，
替代无插件时的三段频（EQ）过渡。插件缺席或模型未就绪时，宿主自动回落三段频，行为与无插件完全一致。

## 架构

```
SDW 音乐播放器（宿主）                       本插件 APK
────────────────────────                    ──────────────────────────────
StemBusManager ──bind action──────────────▶ StemPluginService (AIDL)
  probe / requestPrecomputeWindow()          └─ StemRepository（LRU 缓存，i16le PCM）
  过渡触发前: isPrecomputedWindow?            └─ ModelManager（Spleeter ONNX 按需下载 + SHA256 校验）
    ├─ true  → 4-stem 总线交叉淡化            └─ SeparationEngine（sherpa-onnx / ONNX Runtime）
    └─ false → 三段频（零插件时同款回落）
```

## AIDL 契约（v2）

`com.sdw.music.player.stem.IStemPlugin`，与宿主侧逐字一致：

| 方法 | 说明 |
|---|---|
| `boolean isPrecomputed(String songPath)` | 整曲 4-stem 是否已缓存（v1 遗留） |
| `boolean requestPrecompute(path, sampleRateHint, durationMsHint)` | 请求整曲预计算（fire-and-forget） |
| `ParcelFileDescriptor openStem(path, stemId)` | 打开某轨只读流（**i16le 立体声交织，4 字节/帧**） |
| `void releaseCache(String songPath)` | 释放该曲缓存 |
| `boolean isPrecomputedWindow(path, entryMs, neededMs)` | v2：过渡窗口 `[entryMs, entryMs+neededMs]` 是否已有缓存 |
| `boolean requestPrecomputeWindow(...)` | v2：只预计算过渡窗口（大幅提速，不必整曲） |

发现协议 action：`com.sdw.music.player.action.STEM_PLUGIN`；唤醒：`com.sdw.music.player.action.STEM_WAKE`。

## 推理模型

Spleeter 2stems fp16 ONNX（sherpa-onnx 官方转换，`csukuangfj/sherpa-onnx-spleeter-2stems-fp16`）：

- `vocals.fp16.onnx` ≈ 19.7 MB → 人声轨
- `accompaniment.fp16.onnx` ≈ 19.7 MB → 伴奏轨，再按频段 + 瞬态启发式切为 drums / bass / other

模型经 hf-mirror 按需下载，SHA256 校验，半截文件自删。运行时为预编译
`libsherpa-onnx-c-api.so` + `libonnxruntime.so` + 自写 `libstem_jni.so`。

## 版本要点

- **0.11.3（本次 R8）**：修 ANR —— `onStartCommand` 里立即同步 `startForeground`，根治
  `Context.startForegroundService() did not then call startForeground()`；通知文本经 Binder 线程传入主线程读取。
- **0.11**：省电/通知/无响应修复 —— 下载节流、下载通知与前台通知 ID 撞车、下载缺 `finally` 兜底、
  多候选并发重复下载 39MB、`onCreate` 主线程清缓存导致 ANR。
- **0.10**：R8 混淆 + 资源压缩；stem PCM 由 f32le 改 i16le（旧缓存启动时自动清除）。
- **v2**：新增过渡窗口局部预计算（`isPrecomputedWindow` / `requestPrecomputeWindow`）。

## R8 配置

`isMinifyEnabled = true` + `isShrinkResources = true`，签名用 debug 密钥（可覆盖安装）。
`proguard-rules.pro` 保住：① `SeparationEngine` 静态 JNI 符号名（`Java_com_sdw_stem_plugin_SeparationEngine_*`，
无 RegisterNatives，类名与方法名不可变）；② AIDL 生成的 `IStemPlugin$Stub/Proxy`（跨进程反射）；
③ 清单引用的 Service / Activity / Receiver；④ Parcelable `CREATOR`。

构建（本机已装 gradle 8.13 + NDK 25.1.8937393 + CMake 3.22.1；AGP 8.7.3 的 lint 不认 build-tools 37，
需跳过 `lintVitalAnalyzeRelease`）：

```bash
bash _build_r8.sh
```

产物 `dist/SDWStemPlugin_0.11.3_release_r8.apk`（约 9.5 MB）。
