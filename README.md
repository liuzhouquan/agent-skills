# Agent Skills

公开维护的 Agent skills，包含视频学习、源码学习、中文笔记整理和 Telegram 推送工具。

## Skills

### `study-studio`

围绕多个源码仓库、PDF、Markdown 和文本资料持续提问与学习。在指定目录或主要资料同级的 `<名称>-studyspace/` 中维护 `goal.md`、`plan.md`、`draft.md`、`note/` 和 `assets.json`，疑问、追问和建议先按主题归入草稿，标明成熟度、计划影响及触发条件，适时提议整理笔记或调整学习路线，记录学习目标、背景和下一步。支持“开始验证”“进行提问”开启当前学习范围内的面试问答与追问，结束时先给出继续学习或重点复习建议。可按需配合已安装的Archify生成有源码依据的交互图；结构分析单独按用户需求使用。资源可以保留原位置，无需部署索引服务。

### `source-code-learning`

围绕用户指定的技术机制学习代码库：先明确目标和掌握层级，再建立聚焦的知识地图与代码地图，通过源码路径、符号、调用链和实验结果解释实现，并持久化学习状态以便新会话恢复。学习结论还会标出可迁移到用户项目的做法及适用条件。支持按需配合已安装的Archify解释架构、调用链与状态变化，无此skill时仍可正常使用。

### `bilibili-video-digest`

处理 B 站视频链接：获取字幕和元数据，生成带时间戳的中文笔记，并按要求发送到 Telegram。支持显式提供 Netscape 格式 Cookie 或登记 Cookie 目录、`1-3,7-9` 形式的多分集批量处理，以及按登录态区分的失败原因与退出码。

### `youtube-video-digest`

处理 YouTube 视频链接：获取人工或自动字幕，优先选择中文字幕，生成带时间戳的中文笔记，并按要求发送到 Telegram。支持登录 Cookie 或登记 Cookie 目录、单视频模式，以及按失败原因区分的退出码。

两个 skill 都不会把 Cookie、Bot token、Telegram 配置或视频下载产物放进仓库。

## 安装到 Codex

```bash
git clone https://github.com/liuzhouquan/agent-skills.git
cp -a agent-skills/bilibili-video-digest ~/.codex/skills/
cp -a agent-skills/youtube-video-digest ~/.codex/skills/
cp -a agent-skills/source-code-learning ~/.codex/skills/
cp -a agent-skills/study-studio ~/.codex/skills/
```

使用时直接告诉 Codex：

```text
使用 youtube-video-digest 总结这个视频并发到 Telegram：<YouTube URL>
```

综合学习示例：

```text
使用 study-studio，结合 /work/service、/docs/retry.pdf 学习请求重试设计。
把目标和整理后的问答保存在 /notes/retry-studyspace。
```

源码学习示例：

```text
使用 source-code-learning 学习这个仓库的请求重试机制，目标是能解释实现和调用链。
```

Telegram 配置默认读取 `~/.config/bilibili-video-digest/telegram.env`，两个 skill 可以共用同一个 Bot 和目标聊天。

两个 skill 的笔记目录和 Cookie 目录都保存在本机私有配置中，不受 skill 安装位置影响：

```bash
# B 站
python3 ~/.agents/skills/bilibili-video-digest/scripts/configure_cookies.py --init
python3 ~/.agents/skills/bilibili-video-digest/scripts/configure_cookies.py --set-notes-dir "/absolute/path/to/bilibili-notes"
python3 ~/.agents/skills/bilibili-video-digest/scripts/configure_cookies.py --add-dir "/absolute/path/to/cookies"
python3 ~/.agents/skills/bilibili-video-digest/scripts/configure_cookies.py --check

# YouTube
python3 ~/.agents/skills/youtube-video-digest/scripts/configure_cookies.py --init
python3 ~/.agents/skills/youtube-video-digest/scripts/configure_cookies.py --set-notes-dir "/absolute/path/to/youtube-notes"
python3 ~/.agents/skills/youtube-video-digest/scripts/configure_cookies.py --add-dir "/absolute/path/to/youtube-cookies"
python3 ~/.agents/skills/youtube-video-digest/scripts/configure_cookies.py --list
```

配置文件默认是 `~/.config/bilibili-video-digest/config.json` 与 `~/.config/youtube-video-digest/config.json`（可用 `BILIBILI_DIGEST_CONFIG` / `YOUTUBE_DIGEST_CONFIG` 覆盖），不会提交到 GitHub。首次运行时如果文件不存在，skill 会自动生成不含隐私信息的模板，并在发现其它同名笔记目录时提示改用哪一个。

Cookie 目录与笔记目录也能用环境变量临时覆盖：`BILIBILI_COOKIE_DIRS` / `YOUTUBE_COOKIE_DIRS`（用 `os.pathsep` 分隔）、`BILIBILI_NOTES_DIR` / `YOUTUBE_NOTES_DIR`。`--check`（仅 B 站，YouTube 没有离线登录态接口）会用登录态接口验证 Cookie 是否仍有效，避免把失效 Cookie 误判成「视频没有字幕」。

## 本地验证

每个 skill 都包含结构校验所需的 `SKILL.md`，以及不访问真实视频或 Telegram 的离线测试。
