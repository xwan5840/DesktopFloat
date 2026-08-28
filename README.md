# DesktopFloat for Windows

透明视频桌面悬浮播放器。程序常驻后台，在任意界面输入触发词（默认 `mj` + 回车），即可在屏幕最上层居中播放一个带透明通道的视频——透明区域逐像素透出桌面，鼠标点击穿透，音画同步，播放结束自动关闭。

## 功能特性

- **全局触发**：任意界面输入触发词即可唤起，无需切换窗口
- **逐像素透明**：基于 Win32 分层窗口（`UpdateLayeredWindow`），透明通道不显示，透出底层屏幕内容
- **鼠标穿透**：视频播放时不遮挡、不干扰底层窗口的点击操作
- **音画同步**：视频首帧显示后起播音频，waveOut 流水线播放
- **自适应分辨率**：播放窗口为正方形，边长约为屏幕短边的 70%，居中显示
- **随机播放**：每次触发从素材文件夹随机选取一个视频
- **触发可配置**：触发关键词、是否需要回车均可在 `config.json` 中修改，保存后约 1 秒自动生效，无需重启
- **单实例保护**：重复双击 exe 不会多开
- **纯原生实现**：无 Python / .NET 运行时依赖，C++ Win32 + FFmpeg，解压即用

## 使用方法

1. 将视频文件放入 `视频素材` 文件夹（首次运行会自动创建该文件夹）
2. 双击 `DesktopFloat.exe`（程序常驻后台，无窗口、不在任务栏显示）
3. 在任意界面输入 `mj` + 回车，开始播放
4. 播放中按 `Esc` 可提前关闭；播放结束自动退出覆盖层

## 配置说明（config.json）

```json
{
    "trigger_word": "mj",
    "require_enter": true
}
```

| 字段 | 说明 |
|------|------|
| `trigger_word` | 触发关键词，大小写不敏感，不限字母 |
| `require_enter` | `true` = 输入关键词后按回车触发；`false` = 输完关键词立即触发 |

修改保存后约 1 秒自动生效，无需重启程序。

## 支持的视频格式

**透明通道格式（推荐，可透出桌面）：**

| 容器 | 编码格式 | 说明 |
|------|----------|------|
| WebM | VP9 / VP8 | 体积小，最推荐 |
| MOV | ProRes 4444 | AE / PR 专业导出，质量高、体积大 |
| MOV | Animation / QTRLE | 动画编码 |
| MKV / AVI | FFV1 / PNG | 无损格式 |

**普通格式**：MP4 (H.264/HEVC)、AVI、MKV 等无透明通道格式也可播放，会作为不透明视频铺满播放窗口。

> 注意：画面会拉伸为正方形显示，素材请尽量做成正方形；程序按扩展名识别 `.mov / .mp4 / .webm / .mkv / .avi`。

### 转码命令参考（源视频需自带透明通道）

```bash
ffmpeg -i 输入.mov -c:v libvpx-vp9 -pix_fmt yuva420p -c:a libopus 输出.webm
```

## 目录结构

```
DesktopFloat for Windows v1.0.0/
├── DesktopFloat.exe      主程序（约 900 KB）
├── config.json           触发配置
├── *.dll                 FFmpeg 及依赖库（约 97 个，与 exe 同目录自动加载）
└── 视频素材/              素材文件夹（可随时替换、增删，无需重启）
    └── 支持的格式说明.txt
```

## 技术实现

- **渲染**：纯 Win32 分层窗口 + `UpdateLayeredWindow`，逐像素 alpha（预乘），无需 GUI 框架
- **触发**：`WH_KEYBOARD_LL` 全局低级键盘钩子监听触发词
- **解码**：FFmpeg 库直连（avcodec / avformat / swscale / swresample），解码后转 BGRA 并预乘 alpha
- **音频**：waveOut 4 块缓冲流水线，44100Hz 立体声 s16
- **流畅性**：1ms 定时器精度（`timeBeginPeriod`）、帧队列背压调度、解码与显示线程解耦
- **构建**：MSYS2 UCRT64 + GCC，C++17，`-municode -static-libgcc -static-libstdc++`

```bash
# 编译命令（MSYS2 UCRT64 环境）
g++ -O2 -std=c++17 -municode -static-libgcc -static-libstdc++ \
    -o DesktopFloat.exe mj_overlay.cpp \
    -lavcodec -lavformat -lavutil -lswscale -lswresample -lgdi32 -lwinmm
```

## 版本

- **v1.0.0**（2026-08）
  - 首个公开发布版本
