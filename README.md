# abm-video-translation-share

An Agent Skill that turns overseas short videos, software walkthroughs, and technical tutorials into ready-to-share Chinese packages (subtitled MP4 with original audio preserved, end credit card, companion resource license check, and chat share copy).

这是一个面向各类 AI coding / terminal agent（Claude Code、Codex、Antigravity、Pi、Cursor 等）的纯方法论 Skill：把海外短视频或技术教程制作成可直接发微信／QQ 群的中文分享包。

## 核心特点

- **按环境自适应选路**：开工前探测当前 agent 实际具备的下载器、代理、社媒接口、浏览器／桌面控制、语音转写、视觉／OCR、字体与音视频工具，按授权与实际条件组合执行。
- **默认保留完整原声**：不做人声分离或声音克隆配音，避免破坏音乐制作、声音设计、乐器演示和软件操作类视频的原始听感；片尾拼接静止出处卡前平滑淡出原音轨。
- **精细排版与硬字幕遮盖**：针对不同画幅探测原外语硬字幕真实像素区，铺设完全不透明（`alpha=255`）实底防透字；兼顾无旁白演示段中文标注与「pack in bio」等原平台引导语替换。
- **工程避坑与视觉实测验收**：配套 [references/toolchain-options.md](references/toolchain-options.md) 汇总各环节工具路线取舍，覆盖 `yt-dlp` 代理排查、静态 PNG 叠加防无限循环、中英混排整词折行、ASS 中文断行、逐行紧凑底条与切镜边界抽帧验收，以及无原生看图能力模型的兜底检查策略。
- **配套资源与转发边界核验**：下载第三方免费预设包、工程或工具时核验完整性、统计真实文件数并读取 `README`／许可条款，遇禁止二次分发条款时提醒用户只发官网直链。

## 目录结构

```text
abm-video-translation-share/
├── SKILL.md                         # 主方法论与交付流程
├── references/
│   └── toolchain-options.md         # 获取、理解、渲染、合成路线取舍与避坑参考
├── README.md
└── LICENSE
```

## 安装方式

### 方式一：使用 `skills` CLI

```bash
npx skills add the3asic/abm-video-translation-share
```

### 方式二：手动克隆到对应 Agent 的 Skills 目录

按你使用的客户端选一个目标目录即可：

```bash
# Claude Code
git clone https://github.com/the3asic/abm-video-translation-share.git ~/.claude/skills/abm-video-translation-share

# Codex
git clone https://github.com/the3asic/abm-video-translation-share.git ~/.codex/skills/abm-video-translation-share

# Antigravity / Gemini
git clone https://github.com/the3asic/abm-video-translation-share.git ~/.gemini/skills/abm-video-translation-share

# Pi
git clone https://github.com/the3asic/abm-video-translation-share.git ~/.pi/agent/skills/abm-video-translation-share
```

安装后在对话中提供海外视频链接或本地视频文件，直接要求制作中文分享包即可触发。

## 合规与版权说明

本 Skill 仅用于合规学习与技术交流。使用前请确保遵守目标平台服务条款、原作者版权声明以及配套免费资源的分发许可条款；浏览器登录态读取、桌面操作及第三方资源转发均应以用户明确授权为前提，成品须保留清晰出处与版权归属声明。

## License

[MIT](LICENSE)
