+++
date = '2026-12-24T22:20:00+08:00'
draft = false
title = 'Unity 变速不变调：从 AudioSource.pitch 到 OnAudioFilterRead 手写 SOLA'
categories = ['unity']
tags = ['audio', 'dsp', 'time-stretch', 'sola', 'granular-synthesis', 'onaudiofilterread', 'voice']
+++

## 一句话速览

**Unity 原生 `AudioSource.pitch` 必然同时改变速度与音高**。要「变速不变调」，除了 CRIWARE 等中间件、Audio Mixer 补偿、Asset Store 插件三条现成路线，还有一条零依赖但门槛更高的路：在 `OnAudioFilterRead` 里手写**粒度合成 + 重叠相加（OLA）+ 波形相关性对齐（SOLA/WSOLA）**。本文把这条路的原理、一份流式配音实现的关键参数、音频线程约束和边界逐层拆开。

---

## 一、问题的本质：速度和音高为什么绑在一起

`AudioSource.pitch` 做的事，本质上是对采样序列做**线性重采样**：以 `pitch = r` 播放时，每输出 1 个采样就从源音频前进 `r` 个采样。

| 量 | `pitch = r` 之后 |
|---|---|
| 播放时长 | `T / r` |
| 基频（音高） | `f0 × r` |
| 音色/共振峰 | 同步平移 |

也就是说，**时长缩放和频率缩放是同一个操作的两个侧面**，靠单个 `pitch` 参数不可能只要其中一个。想要「时长变了、音高不变」，必须把**时间轴**和**频轴**解耦：读入速率决定音高，读入位置在时间轴上的推进节奏决定整体速度。这就是时间拉伸（Time Stretch）算法要解决的问题。

---

## 二、四条技术路线

### 路线 1：CRIWARE ADX 中间件（最可靠）

`CriAtomExPlayer.SetDspTimeStretchRatio` 是明确支持「不改变音高、提高播放速度」的商用方案。官方文档给出的接入条件有三个硬性点：

- 需要预先创建带时间拉伸 DSP 的 **Voice Pool**，并调用 `AttachDspTimeStretch()`；
- 播放器必须绑定到该 Voice Pool（指定 Voice Pool 标识符），否则会落到默认 0 号池；
- **Voice Pool 的最大采样率至少为播放波形采样率的 2 倍以上**（例如 32 kHz 波形对应 64000 的池上限）。

```csharp
var pool = new CriAtomExStandardVoicePool(1, 2, 64000 /* >= 2x 波形采样率 */, true, 2104);
pool.AttachDspTimeStretch();
criAtomSource.player.SetVoicePoolIdentifier(pool.identifier);
criAtomSource.player.SetDspTimeStretchRatio(0.5f); // 0.5 = 双倍速、音高不变
```

适合对语音、音乐音质敏感且已经引入音频中间件的商业项目。

### 路线 2：`AudioSource.pitch` + Audio Mixer Pitch Shifter 倒数补偿（近似）

思路是先用 `AudioSource.pitch = r` 改变速度，再用 Audio Mixer 上的 **Audio Pitch Shifter** 设置约 `1 / r` 把音高抵消回来。

但 Unity 内置效果器的能力上限很明确（见 Unity 6000.5 手册）：

| 参数 | 范围 | 默认值 |
|---|---|---|
| Pitch | **0.5x – 2.0x** | 1.0x |
| FFT Size | 256 – 4096 | 1024 |
| Overlap | 1 – 32 | 4 |

它是**频域 FFT 变调**，不是时间拉伸算法；补偿倍数受限（超过 2 倍速就抵不回来），且频域处理对瞬态容易糊，听感只能算「比不补偿好一点」。

### 路线 3：Asset Store 音频编辑插件

多数是编辑器内的**预处理**工具（Time Stretch 模式导出新文件），适合离线批量处理；若要运行时动态变速，必须单独确认是否支持实时处理。

### 路线 4：`OnAudioFilterRead` 自实现 DSP（本文重点）

零依赖、完全可控、可运行时动态变速，也能针对语音/环境音/音乐分别调参；代价是要自己处理加窗、重叠相加、相位对齐、音频线程零分配和颗粒调度。

### 选型速查

| 方案 | 音质 | 运行时动态变速 | 接入成本 | 适用场景 |
|---|---|---|---|---|
| ① CRIWARE 等中间件 | 高 | 支持 | 高（授权 + Voice Pool 配置） | 音乐、剧情语音、品质敏感项目 |
| ② Mixer Pitch Shifter 补偿 | 一般 | 支持 | 低 | 音效、倍速不超过 2x、容忍听感瑕疵 |
| ③ Asset Store 插件 | 视插件而定 | 多为不支持 | 低 | 离线预处理音频资源 |
| ④ 自实现 OLA/SOLA | 可调，取决于实现 | 支持 | 高（自研 + 调参） | 不想引入中间件、流式配音、特殊变速需求 |

---

## 三、自实现的核心：粒度合成 → OLA → SOLA/WSOLA

「段内放慢采样、段间往前跳」这个直觉，正是**粒度合成（Granular Synthesis）**的基本框架：

1. 把音频切成极短的**颗粒**（常见 1–100 ms，宽泛配置下 5–500 ms，密度 1–500 粒/秒）；
2. 颗粒内部按固定速率读取 → 决定**音高**；
3. 颗粒起点在时间轴上按另一个节奏排布 → 决定**整体速度**。

两者解耦，变速不变调就成立了。但**直接「跳」会出事**：相邻颗粒在拼接点的波形相位不连续，听感上是咔嗒声和粗糙的颗粒感。工程上分三步解决：

- **OLA（Overlap-Add）**：给每个颗粒乘窗函数（Hann / 高斯 / 三角），首尾幅度渐变为零；相邻颗粒重叠 25%–50%；重叠区采样值相加，把不连续点掩掉。
- **SOLA / WSOLA**：基础 OLA 仍可能因为相位不一致产生「金属感」。在重叠区搜索一个小的偏移量，让相邻颗粒的波形**互相关最大**（最同相）再叠加，能显著改善语音和音乐的自然度，代价是计算量更大。
- **线性交叉淡化**：简化版做法，不做窗函数，只在重叠区从旧读取位置线性过渡到新读取位置。配合波形相关性搜索，工程上往往够用。

```
源音频时间轴  ──────────────────────────────────────────────►
  段内慢读     ├──── 段 A（step = 1/_speed）────┤
                                  ┌─ 相关性搜索找接得上的点 ─┐
  段间追赶     ···································► Jump ······├──── 段 B ────┤
  重叠区       [淡出旧段 + 淡入新段] = 线性交叉淡化，消除咔嗒声
```

---

## 四、一份流式配音实现的机制拆解

讨论中那份 C# 实现走的不是「基础 OLA」，而是**带两级波形相关性搜索的 SOLA 简化版**，并且面向流式配音做了不少工程处理。下面按机制逐块拆。

### 4.1 关键参数

| 参数 / 变量 | 取值 | 作用 |
|---|---|---|
| `_speed` | 建议 1.0 – 2.0，`volatile` | 变速倍率，可在音频线程外安全改写 |
| `step` | `1f / _speed` | 段内读取步长，决定段内音高 |
| `_hop` | 20 ms 对应帧数 | 每段输出的帧数 |
| `_overlap` | 10 ms 对应帧数 | 段间交叉淡化长度（约 50% 重叠） |
| `SearchSeconds = 0.012` | 12 ms | `BestJoin` 的跳转搜索半径 |
| `HistorySeconds = 0.05` | 50 ms | 保留的历史窗口，超出后裁剪 |

### 4.2 段内慢读 + 段间追赶

- `step = 1f / _speed`：`_speed` 越大，段内读取步长越小，读得越慢；
- `_left = _hop`：每段播放 20 ms 的**输出帧**；
- 一段放完后执行 `Jump`：以 `now`（当前已收到的样本数，即写入头）为基准计算理想跳转点 `ideal = now - length - reach`，再由 `BestJoin` 在 `ideal ± reach` 范围内选出真正「接得上」的位置，`_read` 跳过去。

于是形成「**读得比收得慢，每放完一段就往前追一次**」的节奏。

### 4.3 `BestJoin` / `Closest`：不是随便跳，而是跳到波形同相处

`BestJoin` 在候选区间 `[min, max]` 内寻找起点 `from`，使从 `from` 开始的重叠段与参考段 `next` 的**归一化互相关**最大：

```csharp
// Closest 核心：归一化互相关打分
match += samples[next + i] * samples[from + i];
energy += samples[from + i] * samples[from + i];
score = match / Mathf.Sqrt(energy);
```

搜索分两级：先以 `stride = sampleRate / 6000`（约 1/6000 秒）粗扫，再在粗搜最优点附近逐样本细扫，兼顾速度与精度。

`SearchSeconds = 0.012` 这个数值不是随手定的：注释指出它略长于**低沉男声的基音周期**。相关性搜索窗口必须覆盖至少一个振动周期，才有可能在窗口内找到相位对齐的拼接点；换女声或高音素材时，这个窗口需要重新评估。

### 4.4 重叠区：线性交叉淡化

`_fade` 从 0 递增到 `_overlap`，每个输出帧执行：

```csharp
sample += (Sample(_old) - sample) * _fade / _overlap;
_old += step;
```

即从旧读取位置 `_old` 线性淡到新读取位置 `_read`。相比 Hann 窗更简单，但配合前面的相关性搜索，对配音素材通常足够。

### 4.5 一个容易漏掉的隐含前提

单看 `step = 1f / _speed` 会有一个疑问：**段内读得比正常慢，音高应该是被压低 `1/_speed`，为什么能「还原音高」？**

从公式反推，这套 DSP 的隐含前提应该是：**上游已经以 `_speed` 倍速供流**（典型情况是对流式音频先设了 `AudioSource.pitch = _speed`，或数据源本身以 `_speed` 速率吐出样本），音高已经被抬高了 `_speed` 倍；DSP 段内以 `1/_speed` 重采样，正好把音高拉回原调。紧接着 `ideal = now - length - reach` 把读取头拉回写入头附近，丢弃掉中间多出来的样本，使播放跟得上数据到达的速度。

> 换句话说，这不是「拿一段本地 AudioClip 做 2x 倍速播放」的通用实现，而是**流式配音在追赶数据写入头的同时还原音高**的实现。如果需求是把本地音频直接加速播放，段内读取方向和跳转策略需要重新设计——这是照搬代码最容易踩的坑。

### 4.6 机制示意代码

以下代码按上述机制还原了核心骨架，用于说明结构，**不是原文件的逐字拷贝**，省略了扩容、断言与部分边界保护：

```csharp
private void Process(float[] data, int channels)
{
    int frames = data.Length / channels;
    if (_restart != _seenRestart) { _seenRestart = _restart; Clear(); }

    float step = 1f / _speed;
    if (_left == 0) Jump(step);

    for (int i = 0; i < frames; i++)
    {
        float sample = Sample(_read, step);   // 线性插值读取，音高由 step 决定
        _read += step;

        if (_fade < _overlap)
        {
            sample += (Sample(_old) - sample) * _fade / _overlap; // 线性交叉淡化
            _old += step;
            _fade++;
        }

        // 单声道源复制到各声道（见 5.4 单声道假设）
        for (int c = 0; c < channels; c++) data[i * channels + c] = sample;

        if (--_left == 0) break;              // 一段结束，下次回调前先 Jump
    }
}

private void Jump(float step)
{
    int now = _count;                                          // 已收到样本数（写入头）
    int length = Mathf.Max(1, Mathf.RoundToInt(_overlap * step));
    int ideal = Mathf.Max(0, now - length - _reach);
    int join  = BestJoin(Mathf.Max(0, ideal - _reach),
                         Mathf.Max(0, ideal + _reach), length);

    _old = _read;        // 上一段的读取位置 → 淡出源
    _read = join;        // 新段起点 → 淡入源
    _fade = 0;
    _left = _hop;
}

private int BestJoin(int min, int max, int length)
{
    int stride = Mathf.Max(1, _sampleRate / 6000);             // 粗搜步长
    int next = Mathf.Min((int)_read, _count - length);         // 参考段起点
    int best = min;
    float bestScore = float.NegativeInfinity;

    for (int from = min; from <= max; from += stride)
    {
        float score = Closest(from, next, length);
        if (score > bestScore) { bestScore = score; best = from; }
    }
    for (int from = Mathf.Max(min, best - stride);
             from <= Mathf.Min(max, best + stride); from++)     // 细搜
    {
        float score = Closest(from, next, length);
        if (score > bestScore) { bestScore = score; best = from; }
    }
    return best;
}
```

---

## 五、音频线程上的工程约束

`OnAudioFilterRead` 运行在**音频线程**，这是整个方案最容易翻车的地方：

1. **零分配、零日志、零 LINQ**：回调里不能 `Debug.Log`、不能 `new`、不能用 LINQ。 `_speed` 与 `_restartRate` 用 `volatile` 与主线程通信。
2. **`Array.Resize` 不是严格零 GC**：示例里 `Receive` 在缓冲不够时会扩容，属于低频、可预期的分配；若要追求绝对零 GC，应按最大 `frames` + 历史窗口**预分配固定环形缓冲**，避免任何运行时 `Resize`。
3. **采样率与 DSP 缓冲区**：推荐 48 kHz，DSP Buffer Size 取 256 / 512 / 1024。太小会增加回调频率与调度压力，太大会推高延迟。
4. **单声道假设**：代码注释明确「配音都是单声道，引擎复制到各声道」，因此只取 `data[i * channels]` 计算再写回所有声道。如果源素材是多声道（立体声环境音、音乐），这个前提不成立，需要按声道独立维护状态或先做下混。
5. **换句与历史窗口**：`Restart(sampleRate)` 置 `_restartRate`，下一次 `Process` 先 `Clear()`，避免上一句尾部残音接到新句前面；`Receive` 丢弃超出 `HistorySeconds` 的旧数据，并同步扣减 `_read`、`_old`，保证下标有效。
6. **收尾时机**：`Update` 里等到 `_speed == 1f` 且 `AudioSource` 不再播放时才 `enabled = false`，避免中途停用产生跳变。

---

## 六、边界与调参清单

| 风险点 | 说明 | 建议 |
|---|---|---|
| `_speed` 未钳制 | 过大时 `step` 极小，`length = _overlap * step` 过短，相关性搜索失去意义；过小时 `step > 1`，段内变成加速读取、音高被压低，`ideal` 还可能落到负数被 `Math.Max(0, …)` 钳住导致跳转退化 | 限制在约 **1.0 – 2.0**（配音倍速常见区间） |
| `BestJoin` 下标安全 | `Closest` 访问 `samples[from + i]` 与 `samples[next + i]`，`i < length`；正常路径靠 `Receive` 容量保证与历史窗口兜底，极端倍速或异常缓冲配置下可能越界 | 在 `Jump` 入口加断言，并对 `next + length <= _count` 做保护 |
| 音频线程堆分配 | 唯一非常规分配来自 `Array.Resize` | 预分配固定缓冲替代 |
| 搜索窗口与音高 | `SearchSeconds = 0.012` 针对低沉男声调过 | 女声、高音素材按基音周期重新标定 |
| 线性交叉淡化 | 对鼓点、爆破音等强瞬态仍有轻微模糊；复调音乐易出现相位问题 | 语音、环境音、持续音效果最好；音乐级需求上 Hann 窗 / WSOLA 或直接用专业库 |

---

## 七、复盘：为什么第一反应会漏掉自研 DSP

这次讨论最有价值的其实是最后那句追问——「那你为什么没给出这个方案」。

第一轮回答把「Unity 原生不支持」当成了边界，直接跳到中间件和插件，把**在 `OnAudioFilterRead` 里自己写 DSP**这条路径漏掉了。原因倒也不是技术判断错，而是定位偏了：前三轮都是「现成方案」，开箱即用或低代码；而自实现粒度合成/OLA 属于「从零写信号处理器」，要处理加窗、重叠相加、相位对齐、音频线程零分配、颗粒调度一整套问题，不是配置一下就能用的答案。

但它的优势同样明确：**零依赖、完全可控、可运行时动态变速、可针对具体素材调参**。对不想引入音频中间件、又有流式配音变速需求的项目，这恰恰是最合适的一条路。完整的方案清单应当始终是四条，而不是三条。

> 一个通用的经验：当回答以「引擎原生不支持，所以请用 XX 插件」收尾时，值得多问一句——**能不能在引擎留给我的底层回调里自己实现？** 很多看似必须买中间件的能力，入口其实一直都在。

---

## 小结

- `AudioSource.pitch` 是重采样，速度与音高天然耦合，不可能单靠它做变速不变调。
- 现成路线里，CRIWARE `SetDspTimeStretchRatio` 最稳；Audio Mixer Pitch Shifter 只能做 0.5x–2.0x 范围内的近似补偿；Asset Store 插件多为编辑器预处理。
- 自研路线的核心是**粒度合成 + 重叠相加 + 波形相关性对齐（SOLA/WSOLA）**：段内速率管音高，段间节奏管速度，拼接点靠互相关搜索避免咔嗒声与金属感。
- 真正落地时的难点不在算法公式，而在**音频线程零分配、流式缓冲管理、换句重置、搜索窗口按素材标定**，以及搞清楚 `step = 1/_speed` 背后的上游前提。

## 参考

- [Unity Manual — Audio Pitch Shifter Effect](https://docs.unity3d.com/6000.5/Documentation/Manual/class-AudioPitchShifterEffect.html)
- [Unity ScriptReference — AudioSource.pitch](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/audiosource/pitch)
- [CRIWARE Unity Plugin Manual — 双倍速播放（不改变音高）](https://game.criware.jp/manual/unity_plugin_zh/latest/contents/atom4u_practice_0004_x2speed_playback.html)
- [nick3190/GranularSynthesizer（OnAudioFilterRead 粒度合成实现）](https://github.com/nick3190/GranularSynthesizer)
- [CCRMA — SOLA / WSOLA 时间拉伸相关文献](https://ccrma.stanford.edu/mirrors/lalists/lau/2004/03/0301.html)
