# MOVA Phase 4 结果记录（新 Condition）

## 状态
- 当前状态：已完成支持子集
- 执行脚本：test/mova/run_phase4_filtered.sh
- 配置文件：output/mova_newphase4/config.json
- 输出目录：output/mova_newphase4/
- 说明：参考 test/mova/test.md 的最小素材测试经验，沿用固定 97 帧的当前稳定路径，仅执行 text+image 的短时子集；理论上参数可继续外推，但本轮未做同路径长时验证。

## Condition 明细

### C_half_long
- 状态：⏭️ skipped
- 跳过原因：当前稳定脚本固定为 97 帧短视频；理论上可进一步调参尝试更长序列，但尚未完成与最小测试同路径的长时验证。

### C_full_long
- 状态：⏭️ skipped
- 跳过原因：当前稳定脚本固定为 97 帧短视频；理论上可进一步调参尝试更长序列，但尚未完成与最小测试同路径的长时验证。

### C_half_short
- 状态：✅ done
- 素材：/root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/half_body/13.png + speech prompt
- 实际命令：torchrun --nproc_per_node=1 scripts/inference_single.py --ckpt_path /root/autodl-tmp/avatar-benchmark/models/MOVA/weights/MOVA-360p --cp_size 1 --height 512 --width 512 --num_frames 97 --num_inference_steps 30 --prompt 'A person speaking directly to the camera with natural facial expressions, synchronized lip movements, and gentle upper-body motion.' --ref_path /root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/half_body/13.png --output_path /root/autodl-tmp/avatar-benchmark/output/mova_newphase4/C_half_short.mp4 --offload cpu --remove_video_dit --seed 42
- config 参数：见 output/mova_newphase4/config.json
- 输出路径：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/C_half_short.mp4
- 显存峰值：41109 MB
- 推理生成时间：465 秒
- 日志：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/C_half_short.log
- 失败经验与解决方法：沿用 test/mova/test.md 中已验证的固定 97 帧短视频路径。

### C_full_short
- 状态：✅ done
- 素材：/root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/full_body/1.png + singing prompt
- 实际命令：torchrun --nproc_per_node=1 scripts/inference_single.py --ckpt_path /root/autodl-tmp/avatar-benchmark/models/MOVA/weights/MOVA-360p --cp_size 1 --height 512 --width 512 --num_frames 97 --num_inference_steps 30 --prompt 'A person singing to the camera with expressive facial animation, natural body rhythm, and strong performance energy.' --ref_path /root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/full_body/1.png --output_path /root/autodl-tmp/avatar-benchmark/output/mova_newphase4/C_full_short.mp4 --offload cpu --remove_video_dit --seed 42
- config 参数：见 output/mova_newphase4/config.json
- 输出路径：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/C_full_short.mp4
- 显存峰值：41211 MB
- 推理生成时间：461 秒
- 日志：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/C_full_short.log
- 失败经验与解决方法：沿用 test/mova/test.md 中已验证的固定 97 帧短视频路径。

## LTX-2.3 自定义全身对比（2026-03-29）

本次使用[全身参考图 3](../../input/avatar_img/filtered/full_body/3.png) 和相同的讲话提示词，对照 LTX-2.3 的 768×768、249 帧视频。配置中的项目内路径相对于仓库根目录，外部参照由 `reference` 的实验标识和 `requested_config.output_path` 的文件名定位。以下规格通过 ffprobe 读取本地成片得到。

早先的单进程尝试在 768×768 下收到 SIGKILL。下表记录随后采用的三阶段运行：先导出扩散采样的 latents，再分别解码视频和音频并合成 MP4。三阶段脚本的路径保存在配置中，脚本本身尚未归档到 master。

| 运行配置 | 实测分辨率 | 视频帧数 | 帧率 | 视频 / 音频编码 |
| --- | --- | ---: | ---: | --- |
| [512×512 三阶段配置](config_full_body_3_fusion_prompt_512x512_249f_threestage.json) | 512×512 | 249 | 24 fps | H.264 / AAC |
| [768×768 三阶段配置](config_full_body_3_fusion_prompt_768x768_249f_threestage.json) | 768×768 | 249 | 24 fps | H.264 / AAC |
