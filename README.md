# Mac 游戏库可玩性顾问｜Mac Game Library Advisor

Mac 上想玩 Windows 游戏，先别急着装兼容工具，先看这份清单。

Steam 库躺着一堆 Windows 游戏，Mac 用户常见的做法是先装个兼容层再一个个试，试到第四个发现卡在反作弊上，前面折腾的时间全白费。这个 skill 反过来做：先把库过一遍，哪些原生能跑、哪些靠兼容层能跑且跑得动、哪些根本别想，一次说清楚，再决定要不要动手。

Your Steam library is full of Windows games and you're on a Mac. The usual move is to install a compatibility layer and start guessing game by game — until one hits kernel-level anti-cheat and the whole afternoon is gone. This skill goes the other way around: sweep the library first, sort every title into native / runs well under a compatibility layer / not viable / not enough data, then decide whether it's worth setting anything up.

## 能力范围 / Capabilities

- **可玩性四分类**：Mac 原生、无原生但兼容效果好、兼容效果差或不可行、资料不足（标注"需实机验证"）。原生和需要兼容的分开列，不混在一张表里
- **运行效果分级**：流畅 / 基本可玩 / 勉强能跑 / 不可行。判断依据是玩家在具体机型上的实际帧率和反馈，不是"安装难不难"
- **Mod 可用性**：可用 / 部分可用 / 不可用。看的是 BepInEx、r2modman、创意工坊这些框架在兼容层下能不能跑起来，DLL 注入和 Script Extender 这类通常要单独确认
- **反作弊与启动器风险**：Easy Anti-Cheat、BattlEye、Vanguard、Ricochet 是否有 Mac 豁免；Rockstar Launcher、Ubisoft Connect、EA App 这类第三方启动器会不会拖后腿
- **相似游戏推荐**：按游玩时长和最近游玩反推偏好（不是按拥有数量），只推库里没有的、特别好评以上的、Mac 上跑得动的，并说明具体像你库里哪一款
- **安装配置**：确认之后直接协助配置兼容层（Bridgeplay、Whisky 社区分支、本机已装的 CrossOver 或 GPTK）、装 Mod、处理存档路径差异

- **Four-way playability sort**: native macOS, no native build but runs well, poor or not viable, insufficient data (flagged as "needs a real-hardware test"). Native and compatibility-dependent titles never share a table
- **Performance grading**: smooth / playable / barely runs / not viable — based on reported framerates on specific Mac models, not on how hard the setup is
- **Mod availability**: works / partially works / doesn't. Whether BepInEx, r2modman or Workshop frameworks survive the compatibility layer; DLL injection and Script Extenders usually need a separate look
- **Anti-cheat and launcher risk**: whether Easy Anti-Cheat, BattlEye, Vanguard or Ricochet has a Mac exemption, and whether a Rockstar / Ubisoft / EA launcher gets in the way
- **Similar game picks**: preferences inferred from playtime and recent activity rather than library size, recommending only titles you don't own, rated Very Positive or above, and actually playable on a Mac
- **Setup help**: once you say go, it walks through compatibility-layer setup (Bridgeplay, the Whisky community fork, an installed CrossOver, or GPTK), mod installs, and the save-path differences

## 两条原则 / Two Principles

**每次都现搜，不吃老本。** Mac 游戏兼容性变得比攻略还快，半年前的结论经常已经过期。每次检查都先用 Steam、AppleGamingWiki 的公开接口批量判一遍，再搜 Bridgeplay 和 Whisky 社区分支的兼容列表、PCGamingWiki、ProtonDB，以及 GitHub、Reddit、B 站、YouTube 上的近期实测，不依赖任何内置名单。

**免费优先，现成的优先。** 还在更新的免费兼容层（Bridgeplay、Whisky 社区分支等）、GPTK、串流、本机已装的 CrossOver 都是默认选项；推荐前先看工具最近一次发版，Whisky 原版 2025-04 已归档停更，不作首选。Parallels 这类付费方案，你不问就不提。

**Always search fresh, never from memory.** Mac compatibility rots faster than a walkthrough. Every check first batch-queries the public Steam and AppleGamingWiki endpoints, then searches the Bridgeplay and Whisky-fork compatibility lists, PCGamingWiki, ProtonDB, plus recent hands-on reports from GitHub, Reddit, Bilibili and YouTube. There is no built-in list of "known good" games.

**Free first, and use what's already installed.** Actively maintained free compatibility layers (Bridgeplay, the Whisky community fork, etc.), GPTK, game streaming and a locally installed CrossOver are all default options. Each tool's latest release is checked before it gets recommended; the original Whisky was archived in April 2025 and is no longer a first pick. Paid tools like Parallels come up only if you ask about them.

## 装到哪里 / Installation

### Claude Code

```bash
git clone https://github.com/ruodou233/mac-game-library-advisor.git ~/.claude/skills/mac-game-library-advisor
```

### WorkBuddy / 其它支持 skills 目录的 Agent

```bash
git clone https://github.com/ruodou233/mac-game-library-advisor.git ~/.workbuddy/skills/mac-game-library-advisor
```

或者手动把 `SKILL.md` 放进对应 skill 目录，让 `mac-game-library-advisor/` 下直接就是 `SKILL.md`。

Or copy `SKILL.md` into your agent's skills directory so that `mac-game-library-advisor/SKILL.md` exists.

### 直接解压 .skill 包

[`dist/mac-game-library-advisor.skill`](dist/mac-game-library-advisor.skill) 是 zip 格式，改扩展名后解压即可，包内路径为 `mac-game-library-advisor/SKILL.md`：

```bash
unzip dist/mac-game-library-advisor.skill -d ~/.claude/skills/
```

The `.skill` file is a plain zip with `mac-game-library-advisor/SKILL.md` inside. Rename to `.zip` and extract, or use the command above.

## 隐私 / Privacy

Skill 里不含 Steam ID、登录状态、Cookie 或浏览器路径。需要登录 Steam 时让用户在自己的浏览器里操作，不要密码、不要验证码、不要令牌。可以直接转发给别人。

No Steam ID, session state, cookies or browser paths are baked in. Anything requiring a Steam login happens in your own browser — no passwords, codes or tokens over the chat. Safe to hand to someone else.

<!-- skill-support -->
<a id="skill-help"></a>

## 联系与反馈

> 我在用[错误乱码](https://github.com/ruodou233#找到我)免费分享的「[Mac 游戏库顾问](https://github.com/ruodou233/mac-game-library-advisor)」。有建议、需要帮助，或者想定制新功能，都可以让 AI 帮你[反馈](https://github.com/ruodou233/mac-game-library-advisor/issues/new)或提交 PR。

<details>
<summary>联系方式和更新设置</summary>

小红书「错误乱码」 · 微信公众号「能工智人错误乱码」 · B 站「若逗道人」

[版本](https://github.com/ruodou233/mac-game-library-advisor/tags) · [更新说明](https://github.com/ruodou233/mac-game-library-advisor/releases)　发现新版时，助手会简述变化，问你要不要更新。平时不额外提示版本。想自动检查，可以告诉助手“以后用时帮我查新版”。说“不再提示和检查”即可关闭。支持 Python 3.9+ 的助手可在技能目录运行 `python3 -I scripts/skill_update.py --online`，读取 GitHub 公开版本清单，缓存 24 小时。GitHub 能看到请求来源。脚本不上传对话或本地文件，也不自动安装。

</details>
<!-- /skill-support -->

## License

MIT. 兼容信息来自公开社区，仅供参考，实际体验以你自己机器上的结果为准。

MIT. Compatibility notes come from public community sources and are informational only — what actually happens on your machine is the final word.
