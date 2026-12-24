+++
date = '2026-12-24T22:30:00+08:00'
draft = false
title = 'Unity Android 高清视频播放避坑指南：从超 4K 到 AVC Level 宏块限制'
categories = ['unity']
tags = ['video', 'android', 'avpro', 'sofdec2', 'h264', 'hevc', 'vp9', 'av1', 'mediacodec']
+++

## 一句话速览

**Unity 打包 Android 能不能播超 4K 视频，不取决于 Unity，也不取决于插件，而取决于目标设备的硬件解码器。** 插件只是把"设备能做的事"尽量做稳，突破不了芯片的物理上限。更反直觉的是：Android 生态里连 2K（2560×1440）都可能硬解失败，背后真正的标尺是 **Level + 宏块（Macroblock）预算**，而不是分辨率数字本身。

> 本文整理自一次关于「Unity Android 超 4K 视频播放」的技术问答，并对照 FFmpeg / WebM Project / AOMedia / Wikipedia 的标准表核对了各项参数。

---

## 一、问题的起点：Unity 原生 Video Player 能播超 4K 吗？

不能一概而论。Unity 官方文档对 `VideoPlayer` 的说法其实很保守：可以使用任意分辨率，**前提是目标设备支持**；同时明确警告"并非所有设备都支持大于 640×360 的分辨率"。在 Android 上，原生 `VideoPlayer` 依赖系统 `MediaCodec` 硬解路径，一旦视频超出设备解码能力，典型表现是黑屏、花屏、音画分离甚至直接闪退。

实际项目里，超 4K（5K、8K）翻车通常不是单一原因，而是下面几类问题叠加：

| 故障类型 | 典型诱因 | 表现 |
|---|---|---|
| 编码格式不兼容 | H.265 High Profile、10-bit 色深、高帧率 | 黑屏、花屏、闪退 |
| 非标准分辨率 | 5120×2560 这类"非 2 的幂次"尺寸 | 锯齿、块状伪影 |
| 渲染 API 差异 | Vulkan 管道对高分辨率支持有限，需切 OpenGL ES | 部分插件 8K 播放失败 |
| 内存压力 | 4K 单帧 RGBA 纹理已约 31 MB，8K 约 4 倍 | OOM 闪退 |

一个很典型的社区案例：在 Quest 3 上播放 **5120×2560** 出现锯齿与块状伪影，换成 **4096×2048** 或 **8192×4096** 后问题消失。这说明很多解码器对"面积够大但长宽不是标准档位"的流兼容性很差——**不是算得过来就一定能播**。

---

## 二、插件怎么选：AVPro Video Ultra vs CRIWARE Sofdec2

既然原生组件兜不住，第三方插件几乎是必选项。但两个最常被提到的方案，定位差别其实很大。

### 2.1 AVPro Video Ultra：高分辨率播放的"主力选手"

- 官方宣称支持 **8K+ 视频解码**（在可支持的系统上）；Ultra 版包含全平台核心能力，Android 侧提供了 Vulkan 管道与重写的 OpenGLES 管道。
- ⚠️ **Ultra 版的"解码为 10-bit 纹理"特性不含 Android**（官方仅列 Windows / macOS / tvOS / visionOS / iOS）。想靠 Ultra 在 Android 上吃 10-bit 超 4K 红利，行不通。
- 官方文档明确：分辨率仅受限于硬件解码器能力；超过 4K 通常建议 HEVC (H.265)，因为 H.264 在超 4K 上的通用支持并不普遍。
- 已知坑：带非方形 SAR 标签的 3840×2160 视频曾被错误缩放到 1920×2160 纹理，**3.4.2 已修复**；Quest 3 上 5120×2560 的伪影问题同样存在。

### 2.2 CRIWARE Sofdec2：强在"演出控制"，不是"万能解码"

Sofdec2 编码工具对各编解码器的分辨率上限有明确界定：

| 编解码器 | 编码分辨率上限 |
|---|---|
| AV1 | 7680×4320（8K） |
| VP9 | 4096×2160（4K） |
| H.264 | 4096×2304 |
| Sofdec.Prime（自有） | 4088×2400 |

但编码端能到 8K，不代表 Android 端能流畅播：

- 官方推荐高分辨率走 **H.264 硬解**，CPU 负载低，但仍依赖设备本身的硬解能力。
- **AV1 / VP9 靠软解**，代价极其夸张：CRI 官方实测在 Android 上播 **3840×2160 AV1**，内存占用 **498 MB**，Pixel 5 每帧解码耗时约 **65.6 ms**——而 30 fps 的帧预算只有 33.3 ms。4K 都已吃力，更别说超 4K。
- 它的真正优势是 **Alpha 通道透明视频、多流同时播放、任意纹理映射**这类游戏内演出控制（业界如《公主连结》有类似实践），且授权费用不低。

### 2.3 对比与选型建议

| 维度 | Unity 原生 VideoPlayer | AVPro Video Ultra | CRIWARE Sofdec2 |
|---|---|---|---|
| 超 4K 软件支持 | 取决于系统 | 8K+（硬件允许时） | 编码端 AV1 可达 8K |
| Android 硬解路径 | MediaCodec | 优化硬解 + 自动回退 | 推荐 H.264 硬解 |
| 10-bit 纹理 | 有限 | Ultra 特性**不含 Android** | 视编码/设备而定 |
| 演出能力 | 基础 | 中（纹理、多实例） | 强（Alpha、多流、演出控制） |
| 成本 | 免费 | 商业授权 | 商业授权，通常更贵 |
| 适合场景 | 1080p 及以下常规播放 | **纯高分辨率视频播放首选** | 复杂视频演出 + 预算充足 |

> 补充：Asset Store 上还有 Direct Video for Android、Virex、HISPlayer 等明确宣称支持 Android 4K/8K 的插件，选型逻辑相同——先确认目标设备硬解能力，再看插件的回退策略。

**结论**：单纯的"播超 4K"需求，AVPro Video Ultra 是更成熟、性价比更高的选择；只有需要透明视频、多流叠加等演出能力时才值得上 Sofdec2。

---

## 三、为什么连 2K 都可能播不了？

这是整个问题里最容易被忽略的一环：**Android 的兼容性定义（CDD）并没有把 2K 列为强制解码档位。**

- CDD 对视频解码的强制要求主要围绕 **720p（1280×720）和 1080p（1920×1080）**。
- 2560×1440 这种夹在 1080p 与 4K 之间的档位，厂商可以自行决定是否在固件里放开。
- 于是出现"同芯不同命"：同样的高通平台，有开发者反馈 **Redmi Note 11 Pro+ 5G（Android 13）** 解码 2560×1440 H.264 时收到 147 帧却全部丢弃、直接黑屏；而部分**三星 Android 10 设备**却能正常播放，差别在厂商固件对高通解码器分辨率限制的裁剪。
- 有趣的是，4K 反而因为 HEVC / VP9 在 CDD 中有更明确的 UHD 档位要求，在部分机型上比 2K 更"规范"。

**对项目的意义**：不能假设任何"看起来不高"的分辨率一定安全。要么向下锁 1080p 保最大兼容，要么向上瞄准标准 4K 档位，并且**必须在运行时做能力探测 + 自动降级**。

---

## 四、底层标尺：Level 与宏块到底在约束什么？

### 4.1 Profile 与 Level 的分工

用一个类比：

- **Profile** 决定"用什么工具编码"（Baseline / Main / High / High 10……），对应算法特性与色深/色度采样。
- **Level** 决定"解码器需要有多大力气"，是一组对分辨率、帧率、码率、缓冲区大小的**上限约束**。

H.264 把画面切成 **16×16 像素的宏块（Macroblock, MB）**。解码器的算力预算就体现在几个关键指标上：

| 指标 | 全称 | 约束对象 |
|---|---|---|
| `MaxFS` | Max Frame Size | 每帧最大宏块数 → **分辨率上限** |
| `MaxMBPS` | Max Macroblocks Per Second | 每秒最大宏块数 → **分辨率 × 帧率** |
| `MaxDpbMbs` | Max Decoded Picture Buffer (in MBs) | 参考帧缓冲区上限 → **最大参考帧数 / 内存** |
| `MaxBR` / `MaxCPB` | Max Bitrate / Coded Picture Buffer | 码率与缓冲上限 |

以 **AVC Level 4.1** 为例：`MaxFS = 8192`，`MaxMBPS = 245,760`，`MaxDpbMbs = 32,768`，High Profile 最大码率 62.5 Mbps。

算一笔 1080p30 的账：

```
宽宏块数 = ceil(1920 / 16) = 120
高宏块数 = ceil(1080 / 16) = 68
每帧宏块 = 120 × 68 = 8,160  ≤ 8,192   ✅（刚好贴着上限）
每秒宏块 = 8,160 × 30 = 244,800 ≤ 245,760 ✅（也刚好贴着上限）
```

所以 Level 4.1 能支撑 1080p30，但**提到 1080p60 每秒宏块数翻倍，直接超标**。这就是"标称支持 Level 4.1，却在高帧率下翻车"的数学原因。

### 4.2 一个高频疑问：宏块不超，但长边超过 1920 行不行？

**可以，但还要过"长宽比约束"这一关。**

H.264 标准除 `MaxFS`、`MaxMBPS` 外，还要求水平和垂直方向的宏块数都不能超过 `sqrt(8 × MaxFS)`（FFmpeg `ff_h264_guess_level()` 里就是这两行检查）：

```c
if (width_mbs * width_mbs  > 8 * level->max_fs) continue;
if (height_mbs * height_mbs > 8 * level->max_fs) continue;
```

对 Level 4.1，`sqrt(8 × 8192) = 256` 宏块 = **4096 像素**。于是：

| 分辨率 | 每帧宏块数 | 长边宏块数 | Level 4.1 判定 |
|---|---|---|---|
| 1920×1080@30 | 8,160 | 120 | ✅ 合法（经典组合） |
| 4096×480@30 | 256×30 = 7,680 | 256 | ✅ **合法**：宏块与长边均在限内 |
| 3840×1080@30 | 240×68 = 16,320 | 240 | ❌ 每帧宏块超 8,192 |
| 2048×2048@15 | 128×128 = 16,384 | 128 | ❌ 每帧宏块超 8,192 |

换句话说，**"长边 > 1920"本身不是罪，只要总宏块数、每秒宏块数、DPB、码率、单边长度全部达标，标准层面就是允许的超宽/超高流**。当然，能否被某台真机的固件接受，仍要回到"动态探测 + 真机验证"。

### 4.3 2K 为什么会掉进缝隙里？

2560×1440 换算成宏块：`160 × 90 = 14,400` MB/帧。这个数字**已经超过 Level 4.2 的 `MaxFS = 8,704`**，需要跳到 Level 5.0（`MaxFS = 22,080`）才能覆盖。

而大量中低端/Android 声明的解码器恰好只到 Level 4.1 / 4.2，加上厂商固件往往会进一步裁剪 `max-mbpf`、`max-hq-mbs-per-frame` 之类的参数，2K 硬解失败就完全说得通了。**分辨率看着只比 1080p 大一点，宏块数却直接跨了两个 Level。**

---

## 五、四份标准限制速查表

> 说明：H.264 以 16×16 宏块计；HEVC / VP9 / AV1 改用**亮度样本数（luma samples）**计，因为它们的编码单元不再是固定的 16×16 宏块。码率列统一取常见 Profile 的 Main tier（HEVC / AV1 另注 High tier）。

### 5.1 H.264 / AVC Level 限制表（Table A-1）

数据来源：FFmpeg `libavcodec/h264_levels.c`。

| Level | MaxMBPS (MB/s) | MaxFS (MB/帧) | MaxDpbMbs | 最大码率 High (kbps) | 典型分辨率@帧率 |
|---|---:|---:|---:|---:|---|
| 1 | 1,485 | 99 | 396 | 80 | 176×144@15 |
| 1.1 | 3,000 | 396 | 900 | 240 | 320×240@10 |
| 1.2 | 6,000 | 396 | 2,376 | 480 | 352×288@15 |
| 1.3 | 11,880 | 396 | 2,376 | 960 | 352×288@30 |
| 2 | 11,880 | 396 | 2,376 | 2,500 | 352×288@30 |
| 2.1 | 19,800 | 792 | 4,752 | 5,000 | 352×576@25 |
| 2.2 | 20,250 | 1,620 | 8,100 | 5,000 | 720×480@15 |
| 3 | 40,500 | 1,620 | 8,100 | 12,500 | 720×480@30 |
| 3.1 | 108,000 | 3,600 | 18,000 | 17,500 | 1280×720@30 |
| 3.2 | 216,000 | 5,120 | 20,480 | 20,000 | 1280×720@60 |
| 4 | 245,760 | 8,192 | 32,768 | 25,000 | 1920×1080@30 |
| **4.1** | **245,760** | **8,192** | **32,768** | **62,500** | **1920×1080@30** |
| 4.2 | 522,240 | 8,704 | 34,816 | 62,500 | 1920×1080@60 |
| 5 | 589,824 | 22,080 | 110,400 | 168,750 | 2560×1920@30 |
| **5.1** | **983,040** | **36,864** | **184,320** | **300,000** | **3840×2160@30（4K30）** |
| 5.2 | 2,073,600 | 36,864 | 184,320 | 300,000 | 3840×2160@60（4K60） |
| 6 | 4,177,920 | 139,264 | 696,320 | 300,000 | 7680×4320@30（8K30） |
| 6.1 | 8,355,840 | 139,264 | 696,320 | 600,000 | 7680×4320@60（8K60） |
| 6.2 | 16,711,680 | 139,264 | 696,320 | 1,000,000 | 7680×4320@120 |

> 注：码率列为 High Profile 上限（Baseline / Main / Extended 约为其 0.8 倍）；Level 1b 为 1 的码率翻倍特例（MaxMBPS 1485 / MaxFS 99 / High MaxBR 160 kbps）；`level_idc = Level × 10`，如 Level 4.1 的 SPS 中 `level_idc = 41`。

### 5.2 H.265 / HEVC Level 限制表

数据来源：ITU-T H.265 / Wikipedia。码率列取 Main、Main 10 Profile。

| Level | 最大亮度采样率 (samples/s) | 最大亮度画面大小 (samples) | Main tier 码率 (kbps) | High tier 码率 (kbps) | 典型分辨率@帧率 |
|---|---:|---:|---:|---:|---|
| 1 | 552,960 | 36,864 | 128 | — | 176×144@15 |
| 2 | 3,686,400 | 122,880 | 1,500 | — | 352×288@30 |
| 2.1 | 7,372,800 | 245,760 | 3,000 | — | 640×360@30 |
| 3 | 16,588,800 | 552,960 | 6,000 | — | 960×540@30 |
| 3.1 | 33,177,600 | 983,040 | 10,000 | — | 1280×720@33.7 |
| 4 | 66,846,720 | 2,228,224 | 12,000 | 30,000 | 1920×1080@32 |
| 4.1 | 133,693,440 | 2,228,224 | 20,000 | 50,000 | 1920×1080@64 |
| 5 | 267,386,880 | 8,912,896 | 25,000 | 100,000 | 3840×2160@32 |
| 5.1 | 534,773,760 | 8,912,896 | 40,000 | 160,000 | 3840×2160@64 |
| 5.2 | 1,069,547,520 | 8,912,896 | 60,000 | 240,000 | 3840×2160@128 |
| 6 | 1,069,547,520 | 35,651,584 | 60,000 | 240,000 | 7680×4320@32 |
| 6.1 | 2,139,095,040 | 35,651,584 | 120,000 | 480,000 | 7680×4320@64 |
| 6.2 | 4,278,190,080 | 35,651,584 | 240,000 | 800,000 | 7680×4320@128 |

> 注：Level < 4 仅允许 Main tier；`general_level_idc = Level × 30`（如 Level 5.1 = 153）。相同分辨率下 HEVC 比 H.264 需要更高的 Level 才能覆盖同样帧率。

### 5.3 VP9 Level 限制表

数据来源：WebM Project 官方 VP9 Levels。

| Level | 最大亮度采样率 (samples/s) | 最大亮度画面大小 (samples) | 最大码率 (kbps) | 典型分辨率@帧率 |
|---|---:|---:|---:|---|
| 1 | 829,440 | 36,864 | 200 | 256×144@15 |
| 1.1 | 2,764,800 | 73,728 | 800 | 384×192@30 |
| 2 | 4,608,000 | 122,880 | 1,800 | 480×256@30 |
| 2.1 | 9,216,000 | 245,760 | 3,600 | 640×384@30 |
| 3 | 20,736,000 | 552,960 | 7,200 | 1080×512@30 |
| 3.1 | 36,864,000 | 983,040 | 12,000 | 1280×768@30 |
| 4 | 83,558,400 | 2,228,224 | 18,000 | 2048×1088@30 |
| 4.1 | 160,432,128 | 2,228,224 | 30,000 | 2048×1088@60 |
| 5 | 311,951,360 | 8,912,896 | 60,000 | 4096×2176@30 |
| 5.1 | 588,251,136 | 8,912,896 | 120,000 | 4096×2176@60 |
| 5.2 | 1,176,502,272 | 8,912,896 | 180,000 | 4096×2176@120 |
| 6 | 1,176,502,272 | 35,651,584 | 180,000 | 8192×4352@30 |
| 6.1 | 2,353,004,544 | 35,651,584 | 240,000 | 8192×4352@60 |
| 6.2 | 4,706,009,088 | 35,651,584 | 480,000 | 8192×4352@120 |

> VP9 还额外限制单边最大宽/高（如 Level 5.1 为 8384 像素），以及 tile 数、参考帧数等。

### 5.4 AV1 Level 限制表（节选）

数据来源：AOMedia `aom/av1/encoder/level.c`、FFmpeg `av1_levels.c`。

| Level | 最大画面亮度样本数 | 最大宽×高 | 最大显示采样率 (samples/s) | Main tier 码率 (Mbps) |
|---|---:|---|---:|---:|
| 2.0 | 147,456 | 2048×1152 | 4,423,680 | 1.5 |
| 2.1 | 278,784 | 2816×1584 | 8,363,520 | 3.0 |
| 3.0 | 665,856 | 4352×2448 | 19,975,680 | 6.0 |
| 3.1 | 1,065,024 | 5504×3096 | 31,950,720 | 10.0 |
| 4.0 | 2,359,296 | 6144×3456 | 70,778,880 | 12.0 |
| 4.1 | 2,359,296 | 6144×3456 | 141,557,760 | 20.0 |
| 5.0 | 8,912,896 | 8192×4352 | 267,386,880 | 30.0 |
| 6.0 | 35,651,584 | 16384×8704 | 1,069,547,520 | 60.0 |
| 6.3 | 35,651,584 | 16384×8704 | 4,278,190,080 | 160.0 |

> 注：AV1 从 Level 4.0 起引入 High tier（4.0 为 30 Mbps、6.0 为 240 Mbps、6.3 为 800 Mbps），并额外约束 tile 数量、帧头速率与解码速率。

---

## 六、实操：怎么拿到某台设备的解码能力？

### 6.1 不写代码，先快速摸底

**ADB 命令**（无需装 App）：

```bash
adb shell dumpsys media.player | grep -A 20 "avc.decoder"
```

在输出里找 `profile/levels` 字段，例如 `1/65536 (Baseline/5.2)` 中 `65536` 对应 `AVCLevel52`。也可以直接用 `dumpsys media.codec` 搜索 `video/avc`。注意看 **decoder** 而不是 encoder。

**Codec Info 类 App**（Google Play）：直接列出设备所有编解码器的 Profile / Level、最大分辨率、帧率与色彩格式，适合做真机摸底表。

### 6.2 Unity 侧：Android 运行时查询 AVC Level 与最大帧尺寸

在 Unity C# 里通过 `AndroidJavaObject` 调 `MediaCodecList`：

```csharp
using UnityEngine;

public static class AndroidVideoCapability
{
    private const int REGULAR_CODECS = 0; // MediaCodecList.REGULAR_CODECS

    public static void DumpAvcDecoder()
    {
        using (var list = new AndroidJavaObject("android.media.MediaCodecList", REGULAR_CODECS))
        using (var infos = list.Call<AndroidJavaObject>("getCodecInfos"))
        {
            int count = infos.Call<int>("getLength");
            for (int i = 0; i < count; i++)
            {
                using (var info = infos.Call<AndroidJavaObject>("get", i))
                {
                    if (info.Call<bool>("isEncoder")) continue;
                    // isHardwareAccelerated() 需要 API 21+
                    if (!info.Call<bool>("isHardwareAccelerated")) continue;

                    string[] types = info.Call<string[]>("getSupportedTypes");
                    foreach (var type in types)
                    {
                        if (!type.Equals("video/avc", System.StringComparison.OrdinalIgnoreCase))
                            continue;

                        using (var caps = info.Call<AndroidJavaObject>("getCapabilitiesForType", type))
                        {
                            var levels = caps.Get<AndroidJavaObject[]>("profileLevels");
                            foreach (var pl in levels)
                            {
                                Debug.Log($"[AVC] {info.Call<string>("getName")} " +
                                          $"profile={pl.Get<int>("profile")} level={pl.Get<int>("level")}");
                            }

                            using (var vc = caps.Get<AndroidJavaObject>("videoCapabilities"))
                            using (var size = vc.Call<AndroidJavaObject>("getMaxFrameSize"))
                            {
                                Debug.Log($"[AVC] maxFrameSize = {size.Call<int>("getWidth")}x{size.Call<int>("getHeight")}");
                            }
                        }
                    }
                }
            }
        }
    }

    // 判断某个具体格式是否找得到解码器（API 21+）
    public static bool CanDecodeAvc(int width, int height)
    {
        using (var format = AndroidJavaClass.CallStatic<AndroidJavaObject>(
                   "android.media.MediaFormat", "createVideoFormat", "video/avc", width, height))
        using (var list = new AndroidJavaObject("android.media.MediaCodecList", REGULAR_CODECS))
        {
            // Android 5.0 (API 21) 上 format 不能包含 frame-rate，否则 findDecoderForFormat 会抛异常
            return !string.IsNullOrEmpty(list.Call<string>("findDecoderForFormat", format));
        }
    }
}
```

> 三个必须记住的坑：
> 1. `profileLevels` 是框架层**声明值**，部分厂商固件实际支持能力可能低于声明；
> 2. 只查 Level 不够，还要结合 `VideoCapabilities.isFormatSupported(MediaFormat)` 或直接跑一次真实解码测试；
> 3. 优先选 `isHardwareAccelerated() == true` 的解码器，软解虽然能播但发热与耗电不可接受。

### 6.3 iOS 端：没有"查询设备最大 AVC Level"的公开 API

和 Android `MediaCodecList` 不同，**iOS / AVFoundation 没有直接返回"本机支持的最高 AVC Level"的公开接口**。实务上通常这么做：

1. 从视频流解析 SPS，拿到 `profile_idc` 与 `level_idc`（可用 `CMVideoFormatDescriptionGetH264ParameterSetAtIndex` 或 FFmpeg 解析）。
2. 构造 `CMVideoFormatDescriptionRef`，调用 `VTDecompressionSessionCanAcceptFormatDescription(session, fmtDesc)` 试探当前设备能否接受该格式；或直接尝试 `VTDecompressionSessionCreate`，以创建是否成功作为判据。
3. `VTCopySupportedPropertyDictionary` 可以查到 **编码器**（Encoding）支持的 profile / level / 最大分辨率，但那是编码能力，不能直接等同于解码能力，仅作参考。

也就是说：**iOS 上更可靠的思路是"拿目标视频来问设备能不能播"，而不是"先问设备上限再决定给什么视频"**。

---

## 七、工程落地清单

把上面所有结论收拢成一份可执行的检查表：

| 阶段 | 动作 | 要点 |
|---|---|---|
| 素材制作 | 统一转码为兼容档位 | H.264 High Profile / yuv420p / 30fps；避免 10-bit 与 H.265 High 10 |
| 分辨率选择 | 优先标准档位 | 1080p / 4096×2048 / 8192×4096；避开 5120×2560 等非标准尺寸 |
| 多档位产线 | 同一内容输出 1080p / 4K / 超 4K | 按 Level 与码率预算控制，别只压分辨率忘了降帧率 |
| 运行时探测 | Android 查 `MediaCodecList`；iOS 用 VideoToolbox 试探 | 同时判 Profile、Level、MaxFS、MaxMBPS、内存 |
| 降级策略 | 探测失败自动切低档源 | 允许硬解失败 → 次档硬解 → 避免直接掉进软解 OOM |
| 渲染配置 | 控制 RenderTexture 尺寸 | 4K RGBA 单帧约 31 MB，8K 约 126 MB；注意 Vulkan / GLES 差异 |
| 真机测试 | 建立低 / 中 / 高端 + 不同厂商固件矩阵 | 编辑器能播 ≠ 真机能播；同芯片不同固件表现可能完全不同 |

---

## 八、小结

1. **硬件是天花板**：Unity 原生 VideoPlayer、AVPro Video Ultra、Sofdec2 都无法突破设备硬解上限。
2. **选型看需求**：纯高分辨率播放选 AVPro Video Ultra；需要透明视频 / 多流演出且预算充足再考虑 Sofdec2。
3. **别信"标准分辨率"**：Android CDD 只强制 720p/1080p，2K 反而可能因为跨越 Level 4.2 → 5.0 而失败。
4. **真正要算的是宏块与 Level**：`MaxFS`、`MaxMBPS`、`MaxDpbMbs`、`MaxBR` 和单边长度约束，共同决定一条流能不能过。
5. **探测 + 降级 + 真机矩阵**：这是 Android 高清视频唯一稳妥的工程解法。

---

### 参考来源

- 原始讨论：[DeepSeek 分享会话](https://chat.deepseek.com/share/of0aqanuf2fenbkoeh)
- FFmpeg `libavcodec/h264_levels.c`（H.264 Table A-1）与 `av1_levels.c`
- [High Efficiency Video Coding tiers and levels (Wikipedia)](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding_tiers_and_levels)
- [VP9 Levels and Decoder Testing (WebM Project)](https://www.webmproject.org/vp9/levels)
- [AOMedia `aom/av1/encoder/level.c`](https://aomedia.googlesource.com/aom/+/HEAD/av1/encoder/level.c)
- [Android `MediaCodecList` / `MediaCodecInfo` 官方文档](https://developer.android.com/reference/android/media/MediaCodecList)
