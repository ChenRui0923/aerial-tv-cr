# Aerial 原生 4K 测试交接

更新于 2026-11-29。测试对象是 Aerial 桌面壁纸和界面，不涉及 HDMI 信号源自身的分辨率。

## 从这里继续

1. 用新电脑确认 ADB 已授权，并重新记录面板、Android 窗口和输出模式。若换的是电视，也要重新做所有基线测量。
2. 在 Aerial 中分别显示同图案的 1080p 和 4K HEVC 视频壁纸。每轮采样时先确认 Aerial 在前台，并由电视旁的人近距离观察 1 px 和 2 px 条纹。
3. 另做独立 Android 9 OpenGL ES 探针，用同样图案对比 1080p 和 4K 的 RGBA Surface。这个实验才直接回答桌面图形层能否原生 4K。
4. 拿到真机结果后再决定改 fork 的哪一层。若仅视频层保留 4K，优先做可选的高清壁纸路径。若 RGBA 图层也保留 4K，再考虑适配整个桌面。

## 设备和已知状态

| 项目 | 已观测结果 |
| --- | --- |
| 电视 | Redmi / Xiaomi MiTV-ASTP0，代号 mulan，AML963，55 英寸 BOE |
| 系统 | Android 9 / API 28，固件 `26.3.17.OS3.0.101.0.PSTAATV` |
| Aerial | 官方 standard 2.21，包名 `app.orchard.tv` |
| 面板属性 | `ro.boot.mi.panel_resolution=3840x2160`、`vendor.display-size=3840x2160` |
| 底层输出 | `/sys/class/display/mode` 报 `2160p60hz` |
| Android 界面 | `wm size` 报 `Physical size: 1920x1080`；`dumpsys display` 只列 1920×1080 @ 60Hz |
| 4K UI 能力属性 | `ro.feature.graphics_4kui` 无输出 |
| 实际桌面状态 | 小米 PatchWall 仍是系统 HOME，Aerial 的 HomeGuard 负责接管。保持 ADB 常开已开启 |
| 原壁纸 | 从 Wallpaper Engine `SMH_01` 的 `scene.pkg` 提取的原生 3840×2160 JPEG；Aerial 本机选择 ID 为 `photo:mx1cfmo7`，换电视时请以实际读回值为准 |
| 原前台 | 小米 `ExternalSourceActivity`，即 HDMI 信号源界面 |

Wallpaper Engine 包内的方形 `preview.jpg` 为 1024×1024。4K 照片来自包内 JPEG 纹理，经解码确认是 3840×2160。照片导入成功只证明 Aerial 选中了 4K 原文件，静态桌面仍按 Android 的 1080p 应用界面显示。

## 真机已完成的测试

在 Aerial 主界面显示 3840×2160 HEVC 定帧视频壁纸时，从 `dumpsys window` 确认前台为 `app.orchard.tv/.MainActivity`，并在同一采样窗口读取下列证据：

```text
SurfaceView - app.orchard.tv/app.orchard.tv.MainActivity#0
activeBuffer=[3840x2160:3840,Unknown 0x000011]

HWC: SurfaceView - app.orchard.tv/app.orchard.tv.MainActivity#0
rel     -2 |     Device |    0    0 1920 1080 |    0.0    0.0 3840.0 2160.0
HWC: app.orchard.tv/app.orchard.tv.MainActivity#0
rel      0 |     Client |    0    0 1920 1080 |    0.0    0.0 1920.0 1080.0

MesonHwc2
Calibration: (1920x1080)->(0x0,3840x2160)
FixedSizeModeMgr:(2160p60hz)
```

表列依次为 Z 序、合成类型、目标矩形和源裁切矩形。证据支持 **Aerial 视频 Surface 向硬件合成器提交了 4K 源缓冲**，同时普通桌面层仍走 1080p。HWC 日志里的目标区域仍使用 1080p 逻辑坐标。现阶段没有面板近看或微距证据，不能断言 4K 缓冲的每个像素都独立送显。

1080p 和 4K AVC 素材也上传并选择过，但部分取样时电视已回到 HDMI，不能将那些样本作为有效的 A/B 结果。HDMI 在前台时读到的 Amlogic 视频帧尺寸也不能归因给 Aerial。先前的 HEVC 测试记录中，测试片对应的日志出现 `OMX.google.hevc.decoder`。历史上同机也有 Amlogic HEVC 解码记录，但不能据此把测试片归给硬件解码器。**硬件合成与硬件解码要分别验证。**

测试结束后已恢复 `photo:mx1cfmo7`、清理本次创建的三个测试视频，并确认前台回到 HDMI。没有修改系统显示尺寸、密度、固件或 Aerial 源码。

## 复现视频 A/B

### 准备与备份

从新的电脑运行以下只读检查。将 `<电视IP>:5555` 换成实际地址，首次连接时在电视上确认调试授权。

```text
adb start-server
adb connect <电视IP>:5555
adb devices -l
adb -s <电视IP>:5555 shell getprop ro.product.model
adb -s <电视IP>:5555 shell getprop ro.build.version.sdk
adb -s <电视IP>:5555 shell getprop vendor.display-size
adb -s <电视IP>:5555 shell getprop ro.boot.mi.panel_resolution
adb -s <电视IP>:5555 shell wm size
adb -s <电视IP>:5555 shell dumpsys display
adb -s <电视IP>:5555 shell cat /sys/class/display/mode
adb -s <电视IP>:5555 shell dumpsys window
```

若 Windows 上 ADB 报服务无法启动，先在用户自己的普通 PowerShell 里运行 Google Platform-Tools 中的 `adb.exe start-server`。上次这样启动后可以继续。旧电脑的 TLS 失败属于那台电脑的执行环境，换设备后可重新尝试。不要复制旧电脑的 ADB 私钥。

在 Aerial 的「控制中心 → 个性化」重新扫电视生成的二维码，记录原壁纸、原前台和测试前的视频列表。管理链接包含访问令牌，仅在局域网使用。本文不保存地址、令牌、账号、设备序列号或完整系统转储。

### 生成同源素材

以下脚本用 Python 标准库生成全屏测试图，不依赖历史聊天里的文件。四个区域依次为 1 px 竖条、2 px 竖条、4 px 竖条和 1 px 棋盘格。条纹从偶数像素开始，供 2:1 面积降采样作对照。

```python
from pathlib import Path

width, height = 3840, 2160
black, white, background = bytes((16, 16, 16)), bytes((235, 235, 235)), bytes((60, 67, 78))
tile_width = 1536
left, right = 160, 2144
top, bottom, tile_height = 320, 1220, 640

def stripes(step, phase=0):
    return b"".join(
        white if (x // step + phase) % 2 == 0 else black
        for x in range(tile_width)
    )

one, two, four, inverted = stripes(1), stripes(2), stripes(4), stripes(1, 1)
gap = background * (right - left - tile_width)
prefix = background * left
suffix = background * (width - right - tile_width)
blank = background * width
with Path("aerial-4k-pattern.ppm").open("wb") as output:
    output.write(f"P6\n{width} {height}\n255\n".encode("ascii"))
    for y in range(height):
        if top <= y < top + tile_height:
            output.write(prefix + one + gap + two + suffix)
        elif bottom <= y < bottom + tile_height:
            output.write(prefix + four + gap + (one if y % 2 == 0 else inverted) + suffix)
        else:
            output.write(blank)
```

用带 `libx265` 的 FFmpeg 做同编码的 A/B。HEVC `hvc1`、8-bit `yuv420p`、无音轨。先在电脑上解码抽帧，确认编码后的 4K 左上角仍有亮暗交替，再上电视。可用 `ffprobe` 核对两份文件的实际分辨率。

```text
ffmpeg -loop 1 -framerate 24 -i aerial-4k-pattern.ppm -t 8 -an -vf format=yuv420p -c:v libx265 -preset fast -crf 10 -tag:v hvc1 -movflags +faststart aerial-test-4k.mp4
ffmpeg -loop 1 -framerate 24 -i aerial-4k-pattern.ppm -t 8 -an -vf "scale=1920:1080:flags=area,format=yuv420p" -c:v libx265 -preset fast -crf 10 -tag:v hvc1 -movflags +faststart aerial-test-1080p.mp4
```

### 播放与验收

- 通过 Aerial 管理页把两段 MP4 上传到视频库。分别在壁纸选项中选择单条视频，不选随机轮播或屏保。上一轮通过页面使用的 `api/videos/send?name=…`（原始 MP4 请求体）上传，并用 `api/wallpaper` 表单字段 `id=video:<新视频ID>` 切换。使用接口时以当前版本页面为准。
- 先显示 1080p，再切 4K。等待视频开始播放，每次取样前跑 `adb shell dumpsys window` 检查当前焦点，并在 `adb shell dumpsys SurfaceFlinger` 中找到实际可见的 Aerial Surface。记录 `activeBuffer`、合成类型、`sourceCrop`、`displayFrame` 和底层输出模式。若中途回到 HDMI，丢弃该轮，重新回 Aerial 再采样。
- 人在电视前近看左上条纹，记录是否能分清相邻的亮暗线，右上 2 px 条纹用作对照。拍近照时固定角度和距离，注意摩尔纹。ADB 截图仅供核对内容，不能代替看面板。如果 1080p 的 1 px 区域接近均匀而 4K 的同一区域保留条纹，是 4K 细节确实保留下来的强证据。
- 测完恢复原壁纸和原信号源，只删除本轮上传的测试视频。复核管理页选中项和电视当前前台。

## OpenGL ES 图形探针

原测试电脑没有找到 Android SDK 或 JDK，Google 下载遇到 Windows TLS 错误。**尚未编译、安装或运行独立探针。** 新电脑准备 Android SDK、JDK 和 ADB 即可，不需要修改电视固件。先确认 `adb devices -l`，再构建一个有独立包名、可手动启动的测试 APK，勿注册 HOME 或覆盖正式 Aerial。

- 实现一个全屏 Activity。在 Android 9 上用 `SurfaceView` 加 EGL/OpenGL ES 2.0 或 3.0。分别用 `SurfaceHolder.setFixedSize` 申请 **1920×1080** 和 **3840×2160** 的 RGBA 缓冲，用 `eglQuerySurface` 和 `glGetIntegerv(GL_VIEWPORT)` 记录实际尺寸。缓冲大小与窗口逻辑大小分开记录。
- 用片元坐标 `gl_FragCoord` 生成精确的 1 px、2 px 和 4 px 条纹及棋盘格，避免纹理插值和中间缩放。1080p 模式要渲染同一个 4K 图案的 2×2 像素面积平均，而不是重新生成 1080p 的单像素条纹。这样两轮才能直接比较。
- 记录申请值、EGL 实际尺寸、交换缓冲是否成功、前台 Activity、`SurfaceFlinger` 的真实 `activeBuffer`、源裁切、合成方式与显示矩形，然后做同样的面板观察。能申请 4K 缓冲只算中间结果。探针没有图形性能指标时，勿用静态测试推断完整桌面的动画流畅度。
- 若全屏 RGBA Surface 通过，再加一个 1080p UI 覆盖层复测，模拟 Aerial 的真实叠层。OLED/LCD 面板的拍摄细节、硬件合成路径和性能都可能受叠层影响。通过后，再在 fork 上实现可关闭的实验开关、1080p 回退，并测首页导航、壁纸切换、焦点动画、控制中心和休眠唤醒。
- 若只有视频路径通过，就把目标缩到高清壁纸，保持时钟与图标的原界面层。若两个路径都看不出单像素差异，先记录固件实测，不把 4K 缓冲当作 4K 送显。

## 上游依据

- [Aerial #1461](https://github.com/pengchujin/aerial-tv/issues/1461) 的海信 GX27 是 Android 14 / MT9655。虽然 Android 也只报 1080p，Aerial 1.95 读取 `vendor.display-size` 后，用户强制开启画布取得 3840×2160 Surface、HWC 的 4K 标记和肉眼清晰度提升，同时报告一些掉帧。
- [Aerial 架构文档](https://github.com/pengchujin/aerial-tv/blob/main/docs/ARCHITECTURE.md) 说明了 `UhdCanvas`、`HardwareRenderer` 与视频壁纸 Surface 的关系。Android 9 无法直接使用现有 4K 画布路径，仅修改 SDK 判断无法补齐依赖。
- [Android HardwareRenderer API](https://developer.android.com/reference/android/graphics/HardwareRenderer) 从 API 29 开始提供。Android 9 探针独立使用 EGL/OpenGL ES。
