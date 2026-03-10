# output 模型调研简表

**调研日期**：2026-03-10

**说明**：
- 本文按 `output/` 目录去重统计模型，像 `liveavatar_newphase4`、`liveavatar_official_nearby`、`liveavatar_singleclip_compare` 这类实验目录统一归并到同一个模型。
- `output/monitoring` 不是模型目录，已排除。
- “生成方式”分为三类：`离线扩散`、`离线流式续写（非实时）`、`实时流式/自回归`。
- 个别模型没有公开给出明确的分钟级上限时，本文按官方 README / model card 的公开表述总结；若带“推断”，表示这是基于官方描述做的保守判断。

| 模型 | 对应 output 目录 | 生成方式 | 基座 / 核心模型 | 主要技术创新 | 需要的输入模态 | 是否支持长视频 |
|------|------------------|----------|-----------------|--------------|----------------|----------------|
| [EchoMimic v2](https://github.com/antgroup/echomimic_v2) | `echomimic_v2*` | 离线扩散 | EchoMimic 系列半身人像扩散动画框架（官方强调 semi-body human animation） | 半身人物动画、简化流程、支持参考图与姿态对齐 | `image + audio` | 原生偏短视频，通常 120 帧量级；可滑窗延长，但不算原生长视频 |
| [FantasyTalking](https://github.com/Fantasy-AMAP/fantasy-talking) | `fantasy_talking*` | 离线扩散 | `Wan2.1-I2V-14B-720P` + FantasyTalking 权重 | `Coherent Motion Synthesis`、双阶段音视对齐、可控动作调制 | `image + audio`，可加 `text prompt` 控动作 | 原生以 81 帧短片为主；可分块延长，但不是原生分钟级 |
| [Hallo3](https://github.com/fudan-generative-vision/hallo3) | `hallo3*` | 离线流式续写（非实时） | `CogVideoX-5B I2V` 微调 + `T5-XXL` + `wav2vec2` | 更强动态人像、视频外推（video extrapolation）做长时续写 | `image + audio`，英文音频为主 | 支持，官方明确支持长视频批量/续写，但不是实时 |
| [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | `infinitetalk_newphase4` | 离线流式续写（非实时） | `Wan2.1-I2V-14B-480P` + InfiniteTalk 条件权重 | 稀疏帧视频配音（sparse-frame video dubbing），同时对齐嘴型、头动、身体姿态和表情 | `video + audio` 或 `image + audio` | 支持，官方明确为 unlimited-length |
| [LiveAvatar](https://github.com/Alibaba-Quark/LiveAvatar) | `liveavatar*` | 实时流式/自回归 | `Wan2.2-S2V-14B` + LiveAvatar LoRA / 系统优化 | 算法-系统协同设计、分块自回归、4-step 实时推理 | `image + audio`，可选 `text` | 支持，官方给出 `10,000s+` 连续生成 |
| [LiveTalk](https://huggingface.co/GAIR/LiveTalk-1.3B-V0.1) | `livetalk*` | 实时流式/自回归 | 由双向视频扩散蒸馏出的因果少步自回归视频模型（公开权重为 `1.3B`） | 改进版 on-policy distillation，把多模态视频扩散蒸馏成实时交互 avatar | `image + audio` | 支持，官方强调实时交互与持续流式生成 |
| [LongCat-Video-Avatar](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar) | `longcat_video_avatar_newphase4` | 离线流式续写（非实时） | LongCat-Video 统一模型（13.6B 级） | `AT2V / ATI2V / Video Continuation` 统一建模，`reference skip attention`，`cross-chunk latent stitching` | `audio + text` 或 `audio + text + image`，支持单流/多流音频 | 支持，原生面向分钟级和续写 |
| [LongLive](https://github.com/NVlabs/LongLive) | `longlive_newphase4` | 实时流式/自回归 | `Wan2.1-T2V-1.3B` 自回归长视频模型 | `KV-recache`、`streaming long tuning`、`frame sink`，支持边输入 prompt 边改剧情 | `text`（支持顺序 prompt） | 支持，官方明确 `240s`，并强调面向长视频实时生成 |
| [LTX-2](https://huggingface.co/Lightricks/LTX-2) | `ltx2_newphase4*` | 离线扩散 | Lightricks 原生 `DiT-based audio-video foundation model`（19B） | 原生音视频联合生成，配套空间/时间 latent upscaler，适合多阶段生成 | `text`、`image`、`audio` 的多种组合 | 支持更长片段和多阶段升帧，但官方未强调实时或无限长；更偏高质量离线生成 |
| [MOVA](https://huggingface.co/OpenMOSS-Team/MOVA-720p) | `mova_newphase4` | 离线扩散 | 音频塔 + 视频塔 + 双向交叉注意力桥接的 `MoE` 双塔模型 | 原生单次同步生成视频和音频，避免级联方案的误差累积；强嘴型同步和环境音效 | `text -> video+audio`，`image -> video+audio` | 当前公开版不支持长视频，官方公开时长约 8s |
| [MultiTalk](https://github.com/MeiGen-AI/MultiTalk) | `multitalk_newphase4` | 离线流式续写（非实时） | `Wan2.1-I2V-14B-480P` + MultiTalk 权重 | 多人/多流音频对话视频生成，支持 prompt 控角色互动；`TeaCache` 和 `APG` 缓解长视频颜色漂移 | `multi-stream audio + image + text prompt` | 支持，官方明确到 15s，并有 streaming mode 做更长续写 |
| [OmniAvatar](https://huggingface.co/OmniAvatar/OmniAvatar-14B) | `omniavatar_newphase4*` | 离线扩散 | `Wan2.1-T2V-14B` / `1.3B` + OmniAvatar 权重 | `Adaptive Body Animation`，把语音内容映射为更自然的身体动作；多语言嘴型同步 | `image + audio + text` | 官方未把它定义为分钟级长视频模型；可通过 overlap / 更多 token 延长，属于保守“有限支持” |
| [Ovi](https://github.com/character-ai/Ovi) | `ovi_newphase4` | 离线扩散 | 双 backbone 跨模态融合；官方说明视频分支借鉴 `Wan2.2`，音频分支为自训 5B | 文本或图像条件下同时生成视频和音频，`Twin Backbone Cross-Modal Fusion` | `text` 或 `text + image` | 不支持长视频，当前主打 5s / 10s |
| [Self-Forcing](https://github.com/guandeh17/Self-Forcing) | `self_forcing_newphase4` | 实时流式/自回归 | `Wan2.1-T2V-1.3B` 自回归视频扩散 | 在训练时显式模拟推理 rollout，用 `KV cache` 弥合 train-test gap | `text` | 支持，官方强调实时 streaming；Self-Forcing++ 可到约 4 分 15 秒 |
| [SoulX-FlashTalk](https://huggingface.co/Soul-AILab/SoulX-FlashTalk-14B) | `soulx_flashtalk*` | 实时流式/自回归 | 14B avatar 模型，官方致谢 `InfiniteTalk + Wan + Self-Forcing` 为基础 | `Self-Correcting Bidirectional Distillation` + `Multi-step Retrospective Self-Correction`，兼顾细节与无限流式稳定性 | `image + audio` | 支持，官方明确 real-time infinite streaming |
| [StableAvatar](https://github.com/Francis-Rings/StableAvatar) | `stableavatar*` | 离线流式续写（非实时） | `Wan2.1-Fun-V1.1-1.3B-InP` 视频扩散 Transformer | `Time-step-aware Audio Adapter`、`Audio Native Guidance`、`Dynamic Weighted Sliding-window`，核心目标就是无限长稳定生成 | `image + audio`，通常还配 `text prompt` 提示行为 | 支持，官方明确 `infinite-length` |
| [Wan2.2-S2V](https://huggingface.co/Wan-AI/Wan2.2-S2V-14B) | `wan22_s2v_newphase4*` | 离线扩散 | `Wan2.2-S2V-14B`，Wan2.2 的语音驱动分支 | `MoE` 扩散、影视级审美数据、可选 pose 控制，做 audio-driven cinematic video | `image + audio`，可选 `text prompt` / `pose_video` | 支持比固定短片更长的音频驱动生成，长度可随音频调整；但官方没有把它定义为实时或无限长 |

## 简短结论

- **明确支持实时流式生成**：LiveAvatar、LiveTalk、Self-Forcing、LongLive、SoulX-FlashTalk。
- **支持长视频，但本质是离线分块/续写，不是实时**：Hallo3、InfiniteTalk、LongCat-Video-Avatar、MultiTalk、StableAvatar。
- **更偏短片离线生成**：EchoMimic v2、FantasyTalking、MOVA、Ovi。
- **处在中间地带**：OmniAvatar、LTX-2、Wan2.2-S2V。它们支持更长片段或更复杂条件，但官方没有像 LiveAvatar / StableAvatar 那样明确主打“实时无限长”。

## 主要参考

- EchoMimic v2: <https://github.com/antgroup/echomimic_v2>
- FantasyTalking: <https://github.com/Fantasy-AMAP/fantasy-talking>
- Hallo3: <https://github.com/fudan-generative-vision/hallo3>
- InfiniteTalk: <https://github.com/MeiGen-AI/InfiniteTalk>
- LiveAvatar: <https://github.com/Alibaba-Quark/LiveAvatar>
- LiveTalk: <https://huggingface.co/GAIR/LiveTalk-1.3B-V0.1>
- LongCat-Video-Avatar: <https://huggingface.co/meituan-longcat/LongCat-Video-Avatar>
- LongLive: <https://github.com/NVlabs/LongLive>
- LTX-2: <https://huggingface.co/Lightricks/LTX-2>
- MOVA: <https://huggingface.co/OpenMOSS-Team/MOVA-720p>
- MultiTalk: <https://github.com/MeiGen-AI/MultiTalk>
- OmniAvatar: <https://huggingface.co/OmniAvatar/OmniAvatar-14B>
- Ovi: <https://github.com/character-ai/Ovi>
- Self-Forcing: <https://github.com/guandeh17/Self-Forcing>
- SoulX-FlashTalk: <https://huggingface.co/Soul-AILab/SoulX-FlashTalk-14B>
- StableAvatar: <https://github.com/Francis-Rings/StableAvatar>
- Wan2.2-S2V: <https://huggingface.co/Wan-AI/Wan2.2-S2V-14B>
