# 电影叙事影像研究记录

检索与修订日期：2026-12-02。以下用于摄影原则与风格研究，不是“最流行电影感模板”的排名。摄影实践不因文章较旧就失效，工具与模型能力需以当前可用接口核查。

## 第一手摄影材料

### Kodak：《Past Lives》摄影访谈

[来源正文](https://www.kodak.com/en/motion/blog-post/past-lives/)

证据：摄影师谈及将人物内在状态与外部空间联系起来，依据场景决定构图和摄影处理。

应用：先定义叙事关系，再安排影像；支持 C01 的环境叙事。具体流程和模板由本技能原创整理，不复制影片人物或剧情。

### ARRI：《RRR》摄影师访谈

[来源正文](https://www.arri.com/news-en/alexa-lf-signature-primes-and-skypanels-on-the-film-rrr)

页面日期：2023-03-17。

证据：摄影师讲述时期环境、服装、色彩和有来源依据的灯光如何共同服务视觉表达。

应用：摄影逻辑与场面设计需协调；有电影感的影像不一定昏暗或低饱和。未把影片所用器材写成本技能的模型控制参数。

### 摄影师 Scott Spears：灯光动机

[作者教学文章](https://studentfilmmakers.com/how-to-motivate-your-light-filmmaker/)

应用：用窗、现有灯具等解释受光；不是所有图片都强制单光源。只借鉴摄影概念，不复制文章或布光图。

## 网上图像参考与访问边界

- 《Past Lives》酒吧场景：[刊载页](https://insertmontage.com/past-lives)。观察重点是三人位置、不同视线和桌灯共同形成的关系，而非只提取暖色滤镜。剧照不打包分发、不直接复刻到用户成品。
- 《Perfect Days》公园长椅日间剧照：[刊载页](https://www.sueddeutsche.de/kultur/wim-wenders-perfect-days-film-rezension-japan-toiletten-1.6322339)。图像检索摘要可见两位人物、长椅、树木与斑驳日光；原图网址浏览工具未提供可读内容，因此它仅为检索层面的补充灵感，不作为已完成逐像素观察或技术参数核实的依据。
- 发行方网页的动态内容抓取不完整，不据此臆测整套剧照或调色参数。未观察到的细节保持未知。

## 可查看的公开技能

### fal-ai-community / cinematography

[SKILL.md 源码](https://github.com/fal-ai-community/skills/blob/main/skills/cinematography/SKILL.md)

[光线、镜头与色彩参考](https://github.com/fal-ai-community/skills/blob/main/skills/cinematography/references/lighting-lens-color.md)

核查：读取公开技能与参考正文。借鉴其把模糊风格要求转成镜头／光线等具体指令的方法；本技能重写适合静帧和忠实编辑的流程。其 genmedia 执行方案不导入，不自动安装或请求 fal 密钥。

### fal-ai-community / storytelling

[SKILL.md 源码](https://github.com/fal-ai-community/skills/blob/main/skills/storytelling/SKILL.md)

核查：读取公开正文。参考其明确镜头作用并保持连续性的做法；只在用户要组图时启用相应规划，不沿用视频执行命令。

### 本地技能资料

- `skill-creator`：用于控制技能范围、入口、渐进式参考和结构校验。
- `imagegen`：已有内置图片生成／编辑的执行习惯，保留非破坏保存、原图检查与实际成图验收。

## 本次取舍

原先的海报模板方向已替换为电影影像方向。保留“固定规则／可变内容／逐项验收”的方法；新增原图保留边界和静帧叙事。外部资料只作参考，没有安装外部技能或导入其网络执行行为。

维护时先核查原始来源，分清摄影师陈述、实际可见的画面和本技能的设计推导；不以安装量替代技能质量、不用导演名和摄影机名充当完整提示词。
