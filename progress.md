## 2026-03-05 今日

### 任务内容
1. 配置本地到服务器的 SSH 免密登录
2. 检查远程项目目录 /root/autodl-tmp/avatar-benchmark 是否存在（已存在）
3. 读取远程 claude.md 和 progress.md，了解项目状态
4. 检查远程 git 仓库连接状态（已连接 git@github.com:Jp-17/avatar-benchmark.git）
5. 将本地 prompt-1-20260305.md 同步到远程服务器
6. 完成项目首次 git 初始化提交，推送到 GitHub（master 分支）

### 结果与效果
- SSH 免密登录配置成功
- 远程 git 仓库 GitHub SSH 认证正常
- 三个文件（claude.md、progress.md、prompt-1-20260305.md）已成功推送到 GitHub

### 遇到的问题与解决方法
- 无明显问题，流程顺畅

## 2026-03-05 23:30

### 任务内容
Phase 3 素材收集初步执行：
1. 创建 input/ 目录结构（audio/speech, audio/singing, avatar_img/half_body, avatar_img/full_body, prompt）
2. 从各模型 demo repo 下载音频：A001-A007（7 个语音文件，包含中英文）
3. 从各模型 demo repo 下载半身图片：I001-I006（EchoMimic/StableAvatar/FantasyTalking/Hallo3/OmniAvatar）
4. 从 FantasyTalking 和 StableAvatar 下载全身图片候选：I007/I008（需用户确认）
5. 创建 7 个 prompt 文本文件（P001-P007：演讲/下棋/弹琴/跳舞/微笑/愤怒/悲伤）
6. 写入完整 input.md（含 Condition 组合规划）
7. 配置 GitHub SSH（公钥已由用户添加），切换 remote URL 为 SSH

### 结果与效果
- 英文长时语音获取成功：A007.wav（LiveAvatar boy demo，353s=5.88min，英文）
- 中英文短时语音均有备份，可支持 5s-1min 档位测试
- 7 个 prompt 文件创建完成

### 遇到的问题与解决方法
- **中文长时语音缺口**：YouTube/archive.org 不可访问；HuggingFace 音频数据集均为 parquet 格式无法直接下载单文件；ModelScope AISHELL-3 无音频实体文件。最终 A001（100s 中文）仅支持到 1min 测试，3min/5min 中文档位待补充
- **唱歌音频缺口**：模型 demo 中无符合要求的唱歌音频（Wan2.2 sing.MP3 仅 18.8s）
- **图片分类待确认**：I007/I008 是否全身像、I004/I005 分辨率是否足够，需用户检视

## 2026-03-06 01:30

### 任务内容
Phase 3 素材补充收集：图片审查与大规模候选扩充
1. 逐一查看已有 I001-I008 全部图片，发现问题：I004（儿童野外图）、I007（demo 对比截图）为错误素材；I008 分类为 full_body 但实为半身
2. 从 SadTalker、AniPortrait、EchoMimic v2 refimag set、MimicMotion、UniAnimate 共 5 个源下载候选图片
3. 逐一视觉审查所有候选，筛选质量：LivePortrait 来源的均为名画/艺术品，排除；EchoMimic v2 ref 图质量极佳（1024×1024 AI生成标准半身）
4. 新增候选目录 `input/avatar_img/candidates/`，存放 30+ 张候选图供用户挑选
5. 更新 input.md：为已有图标注审查结果、补充完整候选清单（含推荐等级）、更新待确认事项

### 结果与效果
- 候选半身像：15 张（EchoMimic v2 × 多张、AniPortrait × 3、SadTalker × 多张）
- 候选全身像：3 张（MimicMotion demo1 × 1 亚裔女全身⭐⭐⭐⭐⭐、UniAnimate women × 2 西方女全身）
- 有效 male 候选：AP_lyl.png（中年亚裔男性头肩照，唯一男性候选）
- input.md 已全面更新，待用户挑选确认

### 遇到的问题与解决方法
- **HuggingFace 需认证**：Champ 数据集在 HuggingFace 需登录，无法直接下载全身像
- **LivePortrait 全为艺术品**：其 source 图全是名画（蒙娜丽莎/珍珠耳环少女等），不适合作为真实 avatar 测试素材
- **男性素材稀缺**：各模型 demo 图普遍为女性，男性头像仅从 AniPortrait 获取 1 张（AP_lyl）
- **音频缺口未解决**：中文长时语音（>=5min）仍无法自动下载，须用户提供

## 2026-03-06 03:00

### 任务内容
Phase 3 素材全面整理与扩充（二次迭代）：
1. 自主从 candidates/ 挑选图片，整理至正式目录：删除 I004/I005/I007（错误素材），I008 从 full_body 移入 half_body，新增 I009-I022
2. 扩充图片来源：Hallo（I021 Mr. Bean, 3511×3511）、Hallo2（I020 西方女性面部, 624×624）、SadTalker（I022 坐姿 AI 女性, 800×1200）
3. 扩充音频：从多个模型 demo 收集更多短音频，拼接创建 A008_zh_long.wav（从 228s 扩展至 252s=4.2min 中文），从 MuseTalk 获取 A009（MT_eng, 60s 英文）
4. 搜集唱歌音频：从 Amphion VevoSing 获取 S001-S003（中/英文唱歌示例，9-13s）
5. 新增 prompt P008-P015（坐姿演讲/读书/打电话/招手/点头/唱歌/快乐/惊讶）共 8 个
6. 全面重写 input.md：更新完整素材索引（A001-A009, S001-S003, I001-I022, P001-P015）及 Condition 组合

### 结果与效果
- 半身像：16 张（I001-I016, I020-I022），覆盖亚裔/西方/男性/AI生成/站姿/坐姿
- 全身像：3 张（I017-I019），均为女性站姿
- 音频：英文 A007（5.9min）可覆盖所有档位；中文 A008（4.2min）可覆盖至 3min 档位
- Prompt：15 个（P001-P015），涵盖动作/情景/表情三类
- input.md 全面更新，Condition 组合增加至 30+

### 遇到的问题与解决方法
- **Hallo2 参考图大多为艺术品/绘画**：6 张中仅 HALLO2_6（真实人物面部照）达标，其余为油画/素描/雕塑
- **EchoMimic v2 refimag 同质化**：所有图均为同一 AI 角色"双手摊开"姿势，增加了新背景变体但姿势单一
- **唱歌音频无法获取 3min 以上**：所有 VevoSing 示例均 <15s；OpenSinger/M4Singer 需 HF 认证；其他来源无法访问。只能获取短示例
- **中文音频仍差 5min 目标**：A008 拼接 13 段中文片段后仅 252s=4.2min，仍无法覆盖 5min 档位
- **全身坐姿/男性全身图**：在可访问的 GitHub demo 仓库中未找到，记录为缺口

## 2026-03-06 15:00

### 任务内容
Phase 3 素材清理与 input.md 重写（用户人工筛选后）：
1. 清理 input/audio/speech 中时长 <5s 的音频文件（6 个）：A004(4.2s)、CV_zero_shot(3.5s)、EM1_chunwang(4.9s)、EM2_fighting(4.8s)、EM2_good(4.3s)、EM2_news(4.2s)
2. 根据用户人工筛选后的实际素材状态，全面重写 input.md：
   - 半身像：从 16→13 张（用户移除 I003/I008-I012/I014/I015，新增 ST_full_body_2/ST_full3/ST_full4/LP_s2/LP_s9/HALLO2_1）
   - 全身像：从 3→5 张（I022 从半身移入全身，新增 LP_s0 油画坐姿）
   - 音频：从 29→23 条（删除 6 条 <5s，A008_zh_long 已由用户删除）
   - Condition 组合：中文条件从 A008→A001 作为驱动音频，移除中文 3m/5m 档位（无足够长中文音频）
3. 更新 plan.md Phase 3 状态为已完成
4. 更新 progress.md

### 结果与效果
- 音频清理完成：剩余 23 条语音 + 3 条唱歌，所有音频 >=5s
- input.md 完整重写，准确反映用户筛选后的实际素材：13 张半身像、5 张全身像、15 个 prompt
- 素材类型更丰富：包含真实照片、AI生成图、名画(蒙娜丽莎)、油画等多种风格
- Condition 组合调整为 31 个（i+a2v 12 + t+i2v 14 + t2v 5）

### 遇到的问题与解决方法
- **中文长时音频缺口加大**：A008 已被用户删除，最长中文音频变为 A001(100s=1.7min)，中文 3min/5min 档位完全无法覆盖，需用户补充
- **无其他问题**：用户筛选结果清晰，直接基于实际文件状态重写即可

## 2026-03-10 13:17

### 任务内容
对 `output/` 目录下已经涉及的模型做一次去重调研，整理每个模型的生成方式（离线 / 实时流式）、核心基座模型、主要技术创新、输入模态和长视频能力，并输出一份简表文档。

### 结果与效果
- 新增 `20260310-output-model-summary.md`，按真实模型去重整理了 17 个模型
- 明确区分了三类范式：离线扩散、离线流式续写（非实时）、实时流式 / 自回归
- 识别出当前 `output/` 中明确支持实时流式生成的模型主要是：LiveAvatar、LiveTalk、Self-Forcing、LongLive、SoulX-FlashTalk
- 识别出支持长视频但本质仍是离线分块 / 续写的模型主要是：Hallo3、InfiniteTalk、LongCat-Video-Avatar、MultiTalk、StableAvatar

### 遇到的问题与解决方法
- **`output/` 目录命名存在大量实验后缀**：如 `*_newphase4`、`*_fullaudio`、`*_compare`、`*_archive`。处理方式是先按目录名归并，再按真实模型去重，避免把同一模型误算为多个条目
- **部分模型没有统一的官方 GitHub 入口**：如 LiveTalk、SoulX-FlashTalk、LongCat-Video-Avatar。处理方式是优先采用官方 Hugging Face model card / 官方技术报告作为主来源

## 2026-03-22 03:18

### 任务内容
围绕“借助 Self-Forcing 的训练与蒸馏流程，将 LTX-2 系列模型蒸馏为一个可实时、自回归、流式生成的音视频生成模型”做专项可行性调研：
1. 阅读 `progress.md`、`plan.md`、`AGENTS.md`、`info.md`、`model.md` 与已有 `20260310-output-model-summary.md`，确认项目主线和现有实时/流式模型结论
2. 核查外部一手资料：LTX-2 官方 GitHub/文档、Self-Forcing 官方仓库/项目页、LongLive 官方仓库、LiveAvatar 官方仓库/项目页、StreamAvatar 项目页、Krea Realtime 14B 官方仓库
3. 形成一份专项调研文档 `20260322-ltx2-self-forcing-feasibility.md`
4. 对 `plan.md` 增补一条补充专项调研记录，避免与 benchmark 主线 Phase 混淆

### 结果与效果
- 形成了完整的专项调研文档，覆盖可行性判断、创新点分析、推荐的技术路线、代码组织建议、训练/推理流程、数据需求、资源估算和风险提示
- 明确给出结论：该方向值得做，但第一阶段不宜直接追求“单卡 80G + 长时 + joint audio-video + 高分辨率 + 真正实时”
- 明确建议优先版本：先做 `image + audio -> streaming video` 的 avatar 版，再逐步推进到 joint AV 与长时稳定化
- 明确 teacher 版本风险：截至 2026-03-22，LTX-2 官方仓库 Quick Start 已指向 `LTX-2.3` 22B，而旧资料仍大量引用 19B，后续实验需先锁版本

### 遇到的问题与解决方法
- **公开资料中的 LTX-2 版本表述不一致**：官网/旧资料常写 19B，而官方 GitHub Quick Start 已切换到 `LTX-2.3` 22B。处理方式是在文档中显式写明日期和版本差异，并建议后续研发先锁定 teacher 版本
- **“Self-Forcing 可 data-free”容易被误用到 joint AV/avatar 场景**：video-only 结论不能直接平移到嘴形同步和音画联合生成。处理方式是在文档中将 video-only 与 avatar/joint AV 两类任务分开判断，避免后续路线设定过于乐观

## 2026-11-30 12:26

### 任务内容
整理 phase-3 分支中的筛选素材、实验脚本、模型测试说明和已有专项调研。为筛选素材补充索引，将本地 Python 依赖目录和运行状态文件加入忽略规则。

### 结果与效果
归档 8 个音频、10 张图像和 112 个测试目录文件。对其中 90 个 Shell 脚本执行 bash 语法检查，并解析 3 个 JSON 配置，均通过。

### 遇到的问题与解决方法
测试目录混有本地依赖副本，按路径排除。部分被忽略的本地推理记录与 master 同名文件内容不同，使用独立工作树保留各自版本。
