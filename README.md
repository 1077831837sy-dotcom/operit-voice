# operit-voice

文字转语音，发成 Telegram 语音条。独立模块，不绑定任何特定的聊天桥——你的 bot 拿到回复文本，丢进来就行。

```
你的程序 ──回复文本──> voice.mjs ──GET /tts──> GPT-SoVITS api（要显卡）
                          │
                          └─ffmpeg 转 opus 48k 单声道─> sendVoice ──> Telegram
```

整条链路三步：合成 wav → 转 opus → 上传。Telegram 只认 ogg/opus，直接发 wav 会被当文件，不是语音条。

## 先准备三样东西

**1. 一个能出声的 GPT-SoVITS 服务**

上游 [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)，用 `api_v2.py` 起服务，默认端口 9880。显存 6G 以上，纯 CPU 慢到不可用。起好后 `curl http://127.0.0.1:9880/` 能连通就行。

**2. 一段参考音频 + 它说的那句话**

3～10 秒干净人声，wav。`TTS_REF_AUDIO` 填这个文件在 **TTS 那台机器上** 的路径，`TTS_PROMPT_TEXT` 填音频里说的原文，一个字都别差。音色像不像基本由这一步决定。

**3. 一个从你这台机器能访问到的地址**

最容易卡在这里：TTS 在显卡机器上，程序可能跑在别处。

- **Tailscale**（最省事）：两边都装，直接填 `http://100.x.x.x:9880`。
- **NPS / frp**（自己搭穿透）：公网服务器跑服务端，把家里的 9880 映射出去，填公网地址。NPS 是带 Web 面板的 nps/npc，frp 更裸但配置简单，二选一。
- **同局域网**：`http://192.168.x.x:9880`。

家用宽带 IP 会变，别写死裸 IP，用 Tailscale 或域名。

## 配置

```bash
TG_TOKEN=123456:ABC-your-bot-token
TG_CHAT_ID=123456789            # 也可以命令行传
TTS_BASE=http://127.0.0.1:9880
TTS_REF_AUDIO=/abs/path/ref.wav
TTS_PROMPT_TEXT=参考音频里说的那句原话
TTS_TEXT_LANG=yue               # zh / yue / en / ja ...
TTS_PROMPT_LANG=yue
VOICE_MAX_CHARS=60
VOICE_ALWAYS=1                  # 不加就只在明确要求时出声
FFMPEG=ffmpeg                   # 不在 PATH 里就写绝对路径
```

## 跑

```bash
node --env-file=.env voice.mjs "我在呢，你讲，我听得见。"
# VOICE OK
```

## 接进自己的代码

```js
import { maybeVoice } from './voice.mjs';

// 每条都念
await maybeVoice(reply, { chatId });

// 只在消息里带 #voice 才念
const force = /#\s*voice\b/i.test(reply);
await maybeVoice(reply.replace(/#\s*voice\b/gi, ''), { chatId, force });
```

导出的还有 `synthVoice(text)`（只拿 wav Buffer，自己决定发哪儿）、`sendVoiceNote(chatId, buf)`、`probeTts()`（探活，3 秒超时）、`pickSpoken(text)`（截短成能念的一句）。

## 坑

- **必须转 opus 48k 单声道**，参数照抄 `-c:a libopus -b:a 48k -ar 48000 -ac 1`。
- **`/tts` 很慢**，首次加载模型能到一两分钟，超时按 200 秒给，别用默认 30 秒。
- **长文本不要整段念**，默认截到第一个句号、60 字封顶；纯英文和代码块直接跳过，念出来没意义。
- **端口别混**：api_v2 默认 9880，不少教程写 9881 是自己改过的，以启动日志为准。
- **TTS 不通时**：传 `bankDir` 可以放几个预录 wav 兜底；没有就静默返回 false，不影响调用方。
- **变调**：rubberband 之类慢速处理会有明显回音感，别用，宁可原速。

MIT