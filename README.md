# operit-voice

文字转语音，发成 Telegram 语音条。独立模块，不绑定任何特定的聊天桥——你的 bot 拿到回复文本，丢进来就行。

```
你的程序 ──回复文本──> voice.mjs ──GET /tts──> GPT-SoVITS api（要显卡）
                          │
                          └─ffmpeg 转 opus 48k 单声道─> sendVoice ──> Telegram
```

整条链路三步：合成 wav → 转 opus → 上传。Telegram 只认 ogg/opus，直接发 wav 会被当文件，不是语音条。

## 环境要求

- **Node 20.6+**。用到的 `fetch`、`FormData`、`Blob` 从 Node 18 起就有，但 `node --env-file=.env` 是 20.6 才加的。
- Node 18 也能跑，只是别用 `npm run say`，改成手动把变量喂进去：

```bash
export $(grep -v '^#' .env | xargs) && node voice.mjs "我在呢"
# 或者
env $(grep -v '^#' .env | xargs) node voice.mjs "我在呢"
```

- **ffmpeg，且编进了 libopus**。检查一下：

```bash
ffmpeg -encoders 2>/dev/null | grep libopus
```

有输出才行。没有的话 Ubuntu 装 `ffmpeg`，macOS 用 `brew install ffmpeg`，Windows 用 gyan.dev 的 full build。装在非标准位置就把 `FFMPEG` 指到绝对路径。

- 没有 npm 依赖，不用 `npm install`。

## 2.0 改了什么

- `TTS_BASE` 支持**多个地址**，逗号分隔。前面的连不上就换后面的，成功后记住这个地址，下次先用它。
- 合成失败会按地址轮换重试（`TTS_ATTEMPTS`），发 Telegram 也会重试（`TG_ATTEMPTS`），网络抖一下不再直接失败。
- `probeTts()` 会挨个探活，`node voice.mjs --probe` 一条命令列出哪个通哪个不通。
- 探活超时单独可调（`TTS_PROBE_MS`），跨网络默认 5 秒。

所以手机和电脑**不需要在同一个 WiFi 下**：只要 `TTS_BASE` 里有一个地址是走 Tailscale / frp / 公网域名的，就能用。

## 先准备三样东西

**1. 一个能出声的 GPT-SoVITS 服务**

上游 [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)，用 `api_v2.py` 起服务，默认端口 9880。显存 6G 以上，纯 CPU 慢到不可用。起好后 `curl http://127.0.0.1:9880/` 能连通就行。

**2. 一段参考音频 + 它说的那句话**

3～10 秒干净人声，wav。`TTS_REF_AUDIO` 填这个文件在 **TTS 那台机器上** 的路径，`TTS_PROMPT_TEXT` 填音频里说的原文，一个字都别差。音色像不像基本由这一步决定。

**3. 一个从你这台机器能访问到的地址**

最容易卡在这里：TTS 在显卡机器上，程序可能跑在别处。

- **Tailscale（推荐）**：两边都装、都登录同一个账号，填 `http://100.x.x.x:9880`。跨网络、免公网 IP、免开端口，手机用流量也能连。
- **NPS / frp**：自己搭穿透，公网服务器跑服务端，把家里的 9880 映射出去，填公网地址。NPS 带 Web 面板，frp 更裸但配置简单，二选一。
- **同局域网**：`http://192.168.x.x:9880`。只适合固定场景，换个 WiFi 就断。

家用宽带 IP 会变，别写死裸 IP，用 Tailscale 或域名。

推荐组合：先写跨网络地址，再写一个本机地址兜底。

```bash
TTS_BASE=http://100.101.102.103:9880,http://127.0.0.1:9880
```

## 配置

必填：

- `TG_TOKEN` —— BotFather 给的 token
- `TG_CHAT_ID` —— 发到哪个会话；也可以命令行传 / 调函数时传 `chatId`
- `TTS_BASE` —— 一个或多个地址，逗号分隔，前面的不通自动换后面
- `TTS_REF_AUDIO` —— 参考音频在 TTS 那台机器上的**绝对路径**
- `TTS_PROMPT_TEXT` —— 参考音频里说的原话

有默认值、按需改：

- `TTS_TEXT_LANG` —— 合成文本的语言，默认 `yue`，可选 `zh` / `en` / `ja` / `ko`
- `TTS_PROMPT_LANG` —— 参考音频的语言，要跟音频实际语言一致
- `TTS_SPLIT` —— 切句方式，默认 `cut5`
- `TTS_TIMEOUT_MS` —— 单次合成超时，默认 200000。首次加载模型能到一两分钟，别调小
- `TTS_PROBE_MS` —— 探活超时，默认 5000，跨网络别设太小
- `TTS_ATTEMPTS` —— 所有地址轮完算一轮，轮几轮，默认 2
- `TG_ATTEMPTS` —— 发 Telegram 重试次数，默认 3
- `VOICE_MAX_CHARS` —— 一句话最长念多少字，默认 60
- `VOICE_ALWAYS` —— 设 `1` 就每条都念；不设则只在 `force` 时出声
- `FFMPEG` —— ffmpeg 可执行文件，默认走 PATH

`.env` 已经在 `.gitignore` 里，别提交。

## 跑

```bash
node --env-file=.env voice.mjs "我在呢，你讲，我听得见。"
# VOICE OK

node --env-file=.env voice.mjs --probe
# OK   http://100.101.102.103:9880
# FAIL http://127.0.0.1:9880
```

`--probe` 只探活不发消息，换网络、怀疑 TTS 挂了的时候先跑它。全 FAIL 退出码 2，直接跑文本失败退出码 1。

## 接进自己的代码

```js
import { maybeVoice } from './voice.mjs';

// 每条都念
await maybeVoice(reply, { chatId });

// 只在消息里带 #voice 才念
const force = /#\s*voice\b/i.test(reply);
await maybeVoice(reply.replace(/#\s*voice\b/gi, ''), { chatId, force });
```

导出的还有 `synthVoice(text)`（只拿 wav Buffer，自己决定发哪儿）、`sendVoiceNote(chatId, buf)`、`probeTts()`（任一地址通就 true）、`probeAll()`（逐地址结果）、`pickSpoken(text)`（截短成能念的一句）。

`maybeVoice` 不抛错给调用方：TTS 不通就返回 `false`，聊天桥照常把文字发出去。

## 临时文件和常驻

- 合成过程中会在 `/tmp` 写两个临时文件：`tgv_<pid>_<序号>.wav` 和同名的 `.ogg`，发完在 `finally` 里删掉，异常路径也删。
- 用 `bankDir` 兜底时会写 `/tmp/tgb_<pid>_<序号>.ogg`，同样发完即删。
- 这个模块本身**不落任何状态文件**，跑完就干净。`.gitignore` 里的 `state.json` / `bridge.log` 是给调用它的桥预留的。
- 它也不常驻：`voice.mjs` 是一个函数库加一个一次性命令，进程活到发完就退。要它随时能被叫起来，需要活着的是调用它的那个桥；桥跑在 Android 手机上怎么保活，见 [operit-telegram-bridge](https://github.com/1077831837sy-dotcom/operit-telegram-bridge) 的「长期跑」一节。

## 坑

- **必须转 opus 48k 单声道**，参数照抄 `-c:a libopus -b:a 48k -ar 48000 -ac 1`。
- **`/tts` 很慢**，首次加载模型能到一两分钟，超时按 200 秒给，别用默认 30 秒。
- **长文本不要整段念**，默认截到第一个句号、60 字封顶；纯英文和代码块直接跳过，念出来没意义。
- **端口别混**：api_v2 默认 9880，不少教程写 9881 是自己改过的，以启动日志为准。`TTS_BASE` 里写你实际监听的那个。
- **跨网络先查探活**：`--probe` 全 FAIL 是网络或服务没起；只有第一个 FAIL 是地址写错，回退会救你但会多等一个探活周期。
- **TTS 不通时**：传 `bankDir` 可以放几个预录 wav 兜底；没有就静默返回 false，不影响调用方。
- **变调**：rubberband 之类慢速处理会有明显回音感，别用，宁可原速。

MIT
