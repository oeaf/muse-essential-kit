---
name: muse-essential-kit
description: 新 Muse 必装精选套件安装器。Use when asked to 安装必装套件、装精选 skill、essential kit、新 Muse 初始化。逐项安装下列 14 项并逐项冒烟验收，最后汇报每项装没装上。
---

# Muse 必装精选套件（安装器）

把本文件发给一个新 Muse，它应按下面清单逐项安装、逐项验收、最后汇报。规矩：
- 一项装完先冒烟验证再装下一项；装不上的如实报卡点，不要假装装好。
- 大文件下载把 TMPDIR 设到工作区（/tmp 可能只有 512MB）。
- 不碰用户已有部署与账号；需要登录/密钥的步骤停下来问用户。
- 全部装完后把「交付纪律」写进自己的长期记忆。

## 一、基础纪律类

### 1. video-scrub + image-scrub（视频/图片去元数据）
- 地址：https://github.com/oeaf/video-scrub
- 装法：下载仓内 video-scrub-skill.zip 解压进 skills 目录；再把仓内 image-scrub/SKILL.md 与 scripts/image-scrub.py 一并放进 video-scrub 目录（scripts/ 下）。
- 依赖：node>=18 + ffmpeg/ffprobe；图片侧 Python3 + Pillow。
- 验收：合成一张带 EXIF/文本块的毒 PNG，跑 `python3 scripts/image-scrub.py run <毒图> -o <输出>` 显示 verification passed。
- **交付纪律（写进长期记忆）：以后所有发给用户的视频和图片，先去元数据并验收通过再发，不发原文件。**

## 二、信息获取类

### 2. muse-xkit（免登录读/搜 X）
- 地址：https://github.com/Jonnyhlkw/muse-xkit
- 装法：git clone 进 ~/workspace/custom-skills/local-muse-xkit
- 验收：`python3 scripts/xkit.py status` 出通道矩阵；`search` 一词出真实帖。

### 3. x_post_fetch（读 X 帖全文/长文）
- 说明：自研 helper，基于 api.fxtwitter.com 免登录取帖/长文 Article 全文。
- 装法：若用户给了本地包则装本地包；没有则用等价实现：curl 请求 https://api.fxtwitter.com/status/<帖ID> 取 JSON（长文在 article.content.blocks）。
- 验收：任取一帖 ID 能取到全文。

### 4. curl_cffi（TLS 指纹伪装抓公开页）
- 地址：https://github.com/lexiforest/curl_cffi
- 装法：pip install curl_cffi（建议独立 venv）
- 验收：impersonate="chrome" 请求一个公开页返回 200。

### 5. camoucat（反检测浏览器）
- 地址：https://github.com/daijro/camoucat
- 装法：pip install camoucat 后跑其 fetch 下载浏览器本体（约 1.3GB，TMPDIR 设工作区）
- 验收：无头启动打开 example.com，webdriver 检测为否。

### 6. Lightpanda（批量公开页高速抓取）
- 地址：https://github.com/lightpanda-io/browser
- 装法：下官方 release 二进制放 ~/workspace/tools/lightpanda/
- 验收：LIGHTPANDA_DISABLE_TELEMETRY=true fetch --dump markdown https://example.com 出正文。**用时必须关遥测。**

### 7. yt-dlp（拉视频素材）
- 地址：https://github.com/yt-dlp/yt-dlp
- 装法：pip install yt-dlp 或下官方二进制
- 验收：yt-dlp --version 正常。

## 三、内容生产类

### 8. video-replica（1:1 复刻爆款视频）
- 地址：https://github.com/oeaf/video-replica-skill
- 装法：clone 进 ~/workspace/custom-skills/local-video-replica
- 验收：SKILL.md 与两个模板文件齐全。

### 9. reelbench 三件套（拉片/合成/清元数据）
- 地址：https://github.com/eternityspring/reelbench-skills
- 装法：clone 后把 video-shots、video-sync、video-scrub 三个 skill 目录放进 skills 目录
- 验收：三个 SKILL.md 齐全。

### 10. answer-me-with-html（答案做成一页可视化 HTML）
- 地址：https://github.com/oeaf/answer-me-with-html
- 装法：clone 进 ~/workspace/custom-skills/local-answer-me-with-html
- 验收：node ~/workspace/custom-skills/local-answer-me-with-html/scripts/am.mjs --help 能输出用法。

## 四、协作与工程类

### 11. github-browser-ops（浏览器操作 GitHub 标准流程）
- 地址：https://github.com/oeaf/github-browser-ops
- 装法：clone 进 ~/workspace/custom-skills/local-github-browser-ops
- 要点：GitHub 写操作走已登录浏览器会话；本地改好文件后经 Upload files 整体替换，远端核验再交工；永不用网页编辑器查找替换。

### 12. grill-me（拷问式澄清）
- 地址：https://github.com/mattpocock/skills （只取 grill-me 与 grilling 两个 skill，其余不装）
- 规矩：只许用户点名触发。

## 五、知识库（只读，不用装）

### 13. awesome-skills 技能库总表
- 地址：https://github.com/oeaf/awesome-skills
- 用法：用户发项目链接先查总表有没有、重复当场拦下；默认只收录索引不本地装，用户明确要求才装。
- 专用仓同理按需查：oeaf/uncensored-local-models（无审查模型）、oeaf/model-magnet-links、oeaf/muse-device-control、oeaf/yangmao-playbook、oeaf/verification-unblock-playbook、oeaf/video-making-guides、oeaf/self-media-official-skills、oeaf/foreign-phone-number-playbook。

### 14. douyin-share-download（抖音分享链接下无水印原片）
- 地址：https://github.com/oeaf/douyin-share-download
- 装法：clone 进 ~/workspace/custom-skills/local-douyin-share-download（依赖 curl_cffi，第 4 项已装）
- 要点：分享页 SSR + 匿名访客凭证 ttwid 两次请求取 play_addr，拼 play 直链；移动端 UA；直链有时效现取现下；交付前去元数据。
- 验收：python3 ~/workspace/custom-skills/local-douyin-share-download/scripts/douyin_dl.py --help 能输出用法。

## 汇报格式

逐项报：装上/没装上 + 验收证据（一行）+ 卡点（如有）。最后确认交付纪律已写入长期记忆。
