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

## 自定义对比运行（2026-03-29）

### full_body_3_fusion_prompt_768x768_249f
- 状态：❌ failed
- 参考配置：/root/autodl-tmp/fusion_forcing/test_outputs/ltx23_distilled_compare_20260322_053332/distilled_compare_768x768_249f.mp4
- 请求配置：/root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/full_body/3.png + 同路径 LTX 对比 prompt + 768x768 + 249 帧
- 实际命令：torchrun --nproc_per_node=1 scripts/inference_single.py --ckpt_path /root/autodl-tmp/avatar-benchmark/models/MOVA/weights/MOVA-360p --cp_size 1 --height 768 --width 768 --num_frames 249 --num_inference_steps 30 --prompt '<see output/mova_newphase4/config_full_body_3_fusion_prompt_768x768_249f.json>' --ref_path /root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/full_body/3.png --output_path /root/autodl-tmp/avatar-benchmark/output/mova_newphase4/full_body_3_fusion_prompt_768x768_249f.mp4 --offload cpu --remove_video_dit --seed 42
- config 参数：见 output/mova_newphase4/config_full_body_3_fusion_prompt_768x768_249f.json
- 输出路径：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/full_body_3_fusion_prompt_768x768_249f.mp4
- 尝试 1（前台）：运行至 27/30 后在 2026-03-29 05:24:49 收到 SIGKILL；日志已归档到 /root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_768x768_249f.attempt1_sigkill.log
- 尝试 2（nohup 后台）：运行至 10/30 后在 2026-03-29 06:02:44 再次收到 SIGKILL；主日志为 /root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_768x768_249f.log，nohup 外层日志为 /root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_768x768_249f.nohup.log
- 显存峰值：59679 MB（attempt 2）；attempt 1 在 SIGKILL 前未写回 gpu_peak 文件
- 当前结果：未生成可交付 mp4
- 失败经验与解决方法：当前尚未定位 SIGKILL 来源；已固定脚本、config、主日志与 attempt1 归档日志，作为下一步专项排查输入。

### full_body_3_fusion_prompt_512x512_249f
- 状态：❌ failed（late-stage）
- 参考配置：/root/autodl-tmp/fusion_forcing/test_outputs/ltx23_distilled_compare_20260322_053332/distilled_compare_768x768_249f.mp4
- 请求配置：/root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/full_body/3.png + 同路径 LTX 对比 prompt + 249 帧；本次作为中间规模试探，把分辨率降为 512x512
- 实际命令：bash /root/autodl-tmp/avatar-benchmark/test/mova/run_custom_fullbody3_fusion_prompt_512x512_249f.sh
- config 参数：见 output/mova_newphase4/config_full_body_3_fusion_prompt_512x512_249f.json
- 输出路径：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/full_body_3_fusion_prompt_512x512_249f.mp4
- 监控产物：output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f.memory.csv（5 秒采样，323 行含表头）、output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f.gpu_peak、output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f.memory.events.start
- 进度与失败位置：稳定运行至 30/30 完整结束后，仍在 2026-03-29 15:07:58 收到 SIGKILL；相比 768x768 / 249f 的 attempt 2（10/30）与 attempt 1（27/30），kill 明显后移到了最终收尾阶段
- 显存峰值：47543 MB
- 当前结果：未生成可交付 mp4；nohup 外层日志为空，主日志记录了 30/30 完成后由 torchrun 汇报的 `Signal 9`
- 内存观察：
  - 早期阶段（例如 2026-03-29 14:41:50）`memory.current=128848986112`，`anon=14627749888`，`file=112166055936`
  - 中后期阶段（例如 2026-03-29 15:07:55）`memory.current=126199848960`，`anon=60010684416`，`file=64118816768`
  - 整体表现为 cgroup 内存长期贴近上限运行，前段以 file cache 为主，后段 anon 明显抬升，但直到 30/30 结束前都未中途崩溃
- 失败经验与解决方法：该试探说明 `249f` 本身并非唯一触发因素，`768x768` 分辨率会更早触发 kill；后续更合理的排查方向是继续在 `512` 与 `768` 之间寻找分辨率阈值，而不是重复直撞 `768x768 / 249f`。

### full_body_3_fusion_prompt_512x512_249f_threestage
- 状态：✅ done
- 参考配置：/root/autodl-tmp/fusion_forcing/test_outputs/ltx23_distilled_compare_20260322_053332/distilled_compare_768x768_249f.mp4
- 请求配置：/root/autodl-tmp/avatar-benchmark/input/avatar_img/filtered/full_body/3.png + 同路径 LTX 对比 prompt + 249 帧；本次沿用 `512x512` 中间规模，但把后处理拆成三阶段独立进程
- 实际命令：bash /root/autodl-tmp/avatar-benchmark/test/mova/run_custom_fullbody3_fusion_prompt_512x512_249f_threestage.sh
- config 参数：见 output/mova_newphase4/config_full_body_3_fusion_prompt_512x512_249f_threestage.json
- 输出路径：
  - video-only：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/full_body_3_fusion_prompt_512x512_249f_threestage.mp4
  - with-audio：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/full_body_3_fusion_prompt_512x512_249f_threestage.with_audio.mp4
- 中间产物：
  - video latents：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f_threestage.video_latents.pt
  - audio latents：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f_threestage.audio_latents.pt
- 监控产物：
  - 日志：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f_threestage.log
  - 状态：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f_threestage.status
  - 显存峰值：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f_threestage.gpu_peak
  - 内存采样：/root/autodl-tmp/avatar-benchmark/output/mova_newphase4/logs/full_body_3_fusion_prompt_512x512_249f_threestage.memory.csv（5 秒采样，328 行含表头）
- 三阶段结果：
  - diffusion_export：✅ done
  - video_decode：✅ done
  - audio_mux：✅ done
- 实际产物规格：
  - video-only：`512x512 / 24fps / 249f`
  - with-audio：`512x512 / 24fps / 249f`
- 显存峰值：47543 MB
- 推理总时间：1640 秒
- 成功经验与解决方法：
  - 第一步不再直接沿用“单进程从 diffusion 跑到最终 mp4”的路径，而是拆成 `diffusion_export -> video_decode -> audio_mux` 三个独立进程，避免扩散阶段残留占用影响收尾 decode/save。
  - 自定义 `inference_single_safe_save.py` 初版缺少 `torch.inference_mode()`，首次正式三阶段 run 会在 `prepare_latents` 阶段 OOM；补上后，`512x512 / 249f` 可稳定跑满 `30/30` 并导出 latents。
  - `audio_mux` 初版使用 `os.replace()`，会因为 `/tmp` 与输出目录跨设备触发 `Invalid cross-device link`；改为 `shutil.move()` 后，音频复用与最终 mp4 落盘恢复正常。
