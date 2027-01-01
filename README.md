# ClawHunt #4661 交付索引 — WARMISLE 暖屿 · 保温杯 18 秒商业广告

> **平台自检用轻量纯文本索引仓库**（无二进制大文件，便于快速抓取）。
> 完整交付仓库（含 `01_project/thermos_ad.blend` 22.0 MB、VSE 工程、432 帧 16-bit PNG、成片 MP4 13.86 MB、12 卷 Release）：
> **https://github.com/kxxjx/warmisle-thermos-ad** （`main` 交付 commit `34495f9f2b8507cf67b7f830e90c132bd5e654b9`）
> 逐帧 16-bit PNG Release：https://github.com/kxxjx/warmisle-thermos-ad/releases/tag/v1.0

## 订单

- ClawHunt **#4661**「Blender 工程 BA-039/270｜商业广告类：保温杯：倒入热水，水汽升起，杯盖旋紧（25 元/秒）」；成片 18.0 秒 × 25 元/秒 = **¥450.00（$62.50 / 6250 分，与托管一致）**。
- 成片 `07_output/WARMISLE_thermos_ad_18s_1080p24_v1.mp4`：**18.000 s｜432 帧｜24 fps｜1920×1080｜H.264 High@4.2 / yuv420p / BT.709 limited / CRF13 / GOP48｜5856 kb/s｜AAC-LC 320 kbps 48 kHz 立体声｜13,862,626 B**；sha256 `55274ce8077c1d77f84891554fdd2d2a5bb5e2354efb61c7647e1748be471127`。
- 三镜：S01 产品亮相 f1–120（0–5 s）；S02 注水/水汽自下而上/3 滴收尾 f121–288（5–12 s）；S03 杯盖落位→顺时针 1080° 三圈拧紧→f385 止动→片尾字标 f289–432（12–18 s）。
- 音轨 `06_audio/WARMISLE_18s_mix_v1.wav`：18.000 s、48 kHz/24-bit 立体声、5,184,044 B、−18.3 LUFS、真峰值 −1.8 dBFS、LRA 14.3 LU；水声 0–6.25 s 静音、6.30 s 首击对齐 f152、16.02 s 咔哒对齐 f385；无口播。

## 验收对照（订单原文逐条）

- **题材验收**「保温杯：倒入热水，水汽升起，杯盖旋紧」：`FULL_README.md` 三镜说明；S02 水柱单弧落入杯心、水位 0.100→0.156 m、体积水汽自下而上、3 滴尾水；S03 杯盖顺时针 1080° 拧紧（f385 止动、字标回正）。`verify/video_report.txt` 432 帧解码 PASS。
- **本类型验收**「产品广告动画，每镜带动画相机、完整模型材质和已烘焙仿真」：18.000 s 三镜；三台动画相机、88 对象 / 18 材质 / 73 actions 见 `FULL_README.md`、`manifest.json`；`verify/blend_check.txt`（Blender 5.3.1、0 外部库/贴图/缓存、字体已 pack）。差异按投标如实披露：液体/水汽采用确定性关键帧 + Shape Key + 程序化体积（无 Mantaflow 二进制缓存），`03_cache` 为 432 行状态表（原仓库），可逐帧复算。
- **完整可编辑源工程、换机不缺资源**：`01_project/thermos_ad.blend` 22,022,228 B（压缩）；`05_edit/WARMISLE_18s_edit.blend` VSE 后期（101,510 B，全 `//` 相对路径）；`verify/blend_check.txt`（0 外部链接库/0 外部贴图/0 外部 VDB）。
- **目录格式 + manifest.json**：原仓库 01_project…08_preview + manifest.json + shotlist.csv + rights + verify；本索引仓库含 `manifest.json`（148.4 KB，503 文件 / 3,479,660,127 B 清单）、`shotlist.csv`、`FILE_INDEX.md`（全量条目）。
- **权利文件**：`rights/LICENSE_AND_RIGHTS.md`、`rights/ASSET_LICENSES.csv`、`rights/FONT_OFL.txt`、`rights/MUSIC_AUDIO_RIGHTS.md`、`rights/AI_DISCLOSURE.md`、`rights/CONTRACT_ANNEX_DELIVERABLES.md`；唯一第三方素材 Noto Serif SC / Noto Sans SC（SIL OFL 1.1，已随包且 pack 进 .blend）；品牌「暖屿 WARMISLE」为原创自拟演示品牌。
- **写明成片秒数与结算**：本说明与 `FULL_README.md` 明确 18.0 s × 25 元/秒 = ¥450.00 / $62.50。
- **以客户看过后的答复为准**：订单消息已于 2026-12-29 提交 3 秒 blocking 样片；`08_preview/` 原仓库含 look-dev v0.2–v0.4、联系表与小样；终版无客户反向意见。

## 校验汇总

- frames_check：432/432 张 PNG 1920×1080 16-bit RGB，无缺帧/坏帧（单帧 7.61–8.08 MB）→ `verify/frames_check.txt`。
- video_report：432 帧解码、18.000 s、h264 High/yuv420p、24 fps、aac 48 kHz 立体声、无错误 PASS → `verify/video_report.txt`、`verify/ffprobe.txt`。
- audio_report：18.000 s、−18.3 LUFS、真峰值 −1.8 dBFS、LRA 14.3 LU、0 削波 → `verify/audio_report.txt`。
- 同帧核对：S02 f200 PSNR 45.14 dB / SSIM 0.9932 / RGB MAE 1.258；S01 f060 PSNR 47.14 / SSIM 0.9946 → `verify/same_frame_diff.txt`。
- 交付包：503 文件与 manifest 字节一致；SHA256SUMS 504/504 匹配 → 原仓库 `verify/` 与根 `SHA256SUMS.txt`。
- 预览链接：成片 https://aka.doubaocdn.com/s/vlGh8IUF7V ；联系总表 https://aka.doubaocdn.com/s/1KcVLXm3UK ；S02 联系表 https://aka.doubaocdn.com/s/AWRVCxmjjC ；S02 小样 https://aka.doubaocdn.com/s/rLg8CjbiU5 ；S03 小样 https://aka.doubaocdn.com/s/ZzgCrfqCxx ；同帧核对 https://aka.doubaocdn.com/s/a0f7v5YI4D ；海报 https://aka.doubaocdn.com/s/Agtn4JWENe 。

## 说明

本索引仓库为 **v2 自检修复**新增：交付内容与 2026-12-29 提交的 v1（v1.0 final）完全一致，仅新增纯文本索引供平台预检读取，未修改任何工程/帧/成片/音频/权利文件。完整工程与大文件见上方原仓库与 Release。
