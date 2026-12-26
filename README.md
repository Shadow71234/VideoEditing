# pro-video-editing

An Agent Skill that turns raw video footage into tight, engaging, publish-ready cuts using industry-standard editing principles.

一套可直接用于 AI 助手的视频剪辑与后期出片技能（Skill），覆盖影视级与短视频行业核心标准，适合零基础用户直接出片。

## What's Inside / 核心内容

- **Rule of Six Priority Hierarchy**: Emotion (51%) > Story (23%) > Rhythm (10%) > Eye Trace (7%) > 2D Plane (5%) > 3D Space (4%).
- **6 Essential Editing Elements**: Visuals/B-roll, Pacing, Transitions, Sound Design, Captions/Safe Zones, Color/Exposure.
- **Invisible Cutting Rules**: Exact frame timing for J-Cuts, L-Cuts, Match on Action, Dissolves, and continuous room tone.
- **Short-Form Retention Arc**: First 3-Second Hook, Pattern Interrupts, and Payoff framing.
- **Audio & Color Standards**: Dialogue / SFX / BGM levels, -14 LUFS loudness normalization, and Rec. 709 delivery.
- **6-Step Workflow + Export Cheat Sheet + Pre-Export QA Checklist**.

## Directory Structure / 目录结构

```text
pro-video-editing/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── pro-video-editing/
        └── SKILL.md
```

## Installation / 安装方式

### Option 1: Using `npx skills` (Recommended)

After pushing this repo to GitHub (replace `<your-username>` with your GitHub username):

```bash
npx skills add <your-username>/pro-video-editing --skill pro-video-editing
```

### Option 2: Manual Install

Copy `skills/pro-video-editing/` into your agent's skills directory, or upload `SKILL.md` directly in your assistant's Skills Manager UI.

## Example Prompts / 使用示例

- "Use `pro-video-editing` to cut this 4-minute gameplay recording into a 35-second highlight reel with captions and -14 LUFS audio."
- "帮我按 `pro-video-editing` 规划这段旅行素材的 60 秒短视频剪辑方案和节奏。"
- "Review my rough cut timeline for pacing, J-cuts/L-cuts, audio balance, and export settings."

## License

MIT
