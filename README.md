# Codex 视频无痕打码

给 Codex 一段视频，用一句话或一张圈图指出要去掉的内容。它会按镜头跟踪目标，尝试用同一镜头中的干净画面补回背景，再另存一份视频。

## 复制到 Codex 安装

把下面这句话发给 Codex，按提示允许下载即可。

```text
请用 $skill-installer 安装 https://github.com/610551763-maker/video-seamless-cleanup/tree/main/skills/video-seamless-cleanup ，并检查本机能否使用 FFmpeg 和 FFprobe。
```

安装完成后，另发一条消息试用。如果找不到技能，重启 Codex 再试。

## 第一次使用

把视频放进 Codex 能访问的文件夹，打开该文件夹，把示例中的文件名换成你的素材名。

```text
用 $video-seamless-cleanup 处理「测试.mp4」，去掉右上角台标，保留场景里的招牌。完成后给我成片路径。
```

也可以附上标注截图，或只处理指定时间段。

- **采访**　去掉左下角的人名条和底板，保留对白字幕。
- **字幕**　只去掉第 3 秒到第 8 秒的两行白字，保留背景里的手写文字。
- **标识**　去掉截图红框里的车标和品牌字样，跟随方向盘转动修补。

默认检查全片，在原视频旁另存带 `-clean` 的文件，例如 `测试-clean.mp4`。原片保留。

## 使用前须知

这是一个指导 Codex 处理视频的 Skill。仓库只包含操作规则和界面配置，安装时不会自动安装剪辑软件或模型。实际处理需要可用的视频工具，例如 FFmpeg 和 FFprobe。复杂镜头可能还要用到 Python、OpenCV 或本机剪辑软件。

建议先用几秒钟的片段试跑。当目标长期挡住人物或复杂纹理时，补出的细节可能与原场景有差异。请检查切镜、快速运动和前景遮挡处。

## 无法直接安装时

[下载 ZIP](https://github.com/610551763-maker/video-seamless-cleanup/archive/refs/heads/main.zip) 并解压，将其中 `skills` 下的 `video-seamless-cleanup` 文件夹完整复制到个人技能目录。已有同名文件夹时先备份。

- Windows 默认目录为 `%USERPROFILE%\.codex\skills\`
- macOS 和 Linux 默认目录为 `~/.codex/skills/`
- 设置过 `CODEX_HOME` 时使用该目录下的 `skills` 子目录

确认文件结构是 `skills/video-seamless-cleanup/SKILL.md`，然后重新打开 Codex。
