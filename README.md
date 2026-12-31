# Gemini学生认证，日本区30元pro教程（2027 最新实测）

> 基于 [原实践帖](https://linux.do/t/topic/3206980) 整理优化，结合实操常见卡点补充了完整图文流程、日区三档方案对比、地区机制区分、排错指南与常见问题 FAQ。

## 维护者网站与配套 AI 资源

| 入口 | 内容与直达链接 |
| :--- | :--- |
| **[🎁 AI 福利站 · 免费教程与排错](https://gptwelfare.com/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-welfare-home)** | [Gemini 学生认证与日区最新教程](https://gptwelfare.com/guides/gemini-student-guide/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-gemini-guide) ｜ [SheerID 排错指南](https://gptwelfare.com/guides/sheerid-student-verify/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-sheerid-guide) ｜ [Codex 怎么充值（2027 最新教程）](https://gptwelfare.com/guides/codex-recharge/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-codex-guide) ｜ [GPT 怎么充值（2027 避坑指南）](https://gptwelfare.com/guides/gpt-recharge/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-gpt-guide) ｜ [Codex / GPT 怎么接短信验证（2027 实操）](https://gptwelfare.com/guides/codex-welfare-sms-guide/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-codex-sms-guide) |
| **[🛍️ GoodShopit · 现货直充与过验](https://goodshopit.online/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-shop-home)** | [Google 一次性接码（¥3·现货）](https://goodshopit.online/products/goodshop-google-sms-once?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-google-sms) ｜ [ChatGPT Plus 直充（¥119/月起·含 Codex）](https://goodshopit.online/products/goodshop-gpt-plus-direct?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-gpt-plus) ｜ [Codex 单次接码（¥3）](https://goodshopit.online/products/codex-phone-once-channel-2?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-codex-sms) ｜ [Gemini 日/美区正价直充（Plus ¥50起）](https://goodshopit.online/products/google-ai-jp?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=top-google-ai-jp)（实时价格与库存以页面为准） |
| **🛠️ 同系列开源免费工具站（Codex / Claude / Gemini）** | [⚡ Codex 中文免费工具站](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/)（[🚨 Tibo 官方重置实时查询](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/tibo-reset/) · [💰 全 6 档点数比价](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/codex-recharge/) · [⏱️ 5h/周额度查询](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/quota-checker/)） ｜ [codex-login-troubleshooter（登录 7 项自检）](https://github.com/betterzhu6-glitch/codex-login-troubleshooter) ｜ [ai-cli-env-doctor（三大 CLI 体检）](https://github.com/betterzhu6-glitch/ai-cli-env-doctor) |

> [!TIP]
> **2026-12-31 / 2027 跨年现货分流提示（实时价格与库存以商品页为准）**：
> - **① 低门槛高频过验现货（SheerID / Pro 3M 免卡当前暂售罄）**：
>   - **卡在 Google 手机短信验证**：[Google 一次性短信接码（参考 ¥3 · 现货）](https://goodshopit.online/products/goodshop-google-sms-once?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-google-sms)（仅收 1 条验证码，建议走到输号页再取号）｜ **反重力客户端验证**：[Antigravity 自助验证（参考 ¥9.9 · 现货）](https://goodshopit.online/products/goodshop-antigravity-verify?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-antigravity)。
> - **② 主力 AI 编程 · ChatGPT Plus 与 Codex（现货推荐）**：
>   - 核对 [ChatGPT Plus 本人账号直充（参考 ¥119/月起 · 免交密码含 Codex）](https://goodshopit.online/products/goodshop-gpt-plus-direct?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-gpt-plus) ｜ [Codex 单次接码（参考 ¥3 · 过 `add-phone`）](https://goodshopit.online/products/codex-phone-once-channel-2?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-codex-sms) ｜ [🚨 Tibo 重置倒计时](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/tibo-reset/) ｜ [💰 Codex 6 档点数比价](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/codex-recharge/) ｜ [⏱️ 本地 5h/周额度查询](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/quota-checker/) ｜ [Codex 怎么充值完整教程](https://gptwelfare.com/guides/codex-recharge/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-codex-recharge)。
> - **③ 免学生证明 · Gemini 正价本人直充 / 绑卡兑换（按预算分层）**：
>   - **无外币卡正价直充**：[Gemini 日区本人直充（Plus ¥50 起 / Pro ¥155 · 现货）](https://goodshopit.online/products/google-ai-jp?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-google-ai-jp) ｜ [Gemini 美区本人直充（Plus ¥50 起 / Pro ¥165 · 现货）](https://goodshopit.online/products/google-ai-us?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-google-ai-us)（官方正价订阅、开通后自动关闭续费）。
>   - **已有外币卡**：[Gemini Plus 12M 兑换链接（参考 ¥29.9 · 需自备外币卡）](https://goodshopit.online/products/goodshop-prodseller-geminiplus12m?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=tip-geminiplus12m)。

---

## 前置准备清单

开始前建议先确认以下 4 项条件：

1. **Google 账号**：一个可正常登录使用的 Google 账号（必须）。
2. **优质日本代理节点**：避免被严重滥用的公共节点（节点质量直接影响学生优惠识别与绑卡成功率）。
3. **外币支付方式**：支持外币扣款的 Visa / Mastercard（实测招商银行万事达可正常绑卡支付）。
4. **学生证明材料**：学信网在籍报告（真实在校生直接提交；非在校/已毕业可参考下文做法，其他渠道推荐加入频道 [https://t.me/goodshop58888](https://t.me/goodshop58888) 获取购买代过）。

---

## 第一步：准备 Google 账号

确保已有可用的 Google 账号并处于登录状态。建议保持账号近期操作环境稳定，不要在短时间内频繁跨多国切换 IP。

---

## 第二步：申请并通过学生认证（SheerID）

打开 [Google 学生认证页面](https://one.google.com/ai-student?g1_landing_page=75&otzr=1)。

> [!IMPORTANT]
> 这一步是**两段式流程**：**先填写学校与个人表单并点击验证按钮，提交后才会进入上传证明材料的页面**（不是一打开就有上传按钮）。

### 2.1 填写验证表单（关键：地区选台湾）

- **国家/地区选择「台湾」**：在台湾地区下可以直接搜索并选择**中国内地高校名称**。
- **时效补充（2026-12）**：SheerID 学校白名单与地区审核规则会动态收紧。如果当前在台区已无法搜到内地高校或频繁秒拒，可先查看持续更新的 [SheerID 排错与 verificationId 获取指南](https://gptwelfare.com/guides/sheerid-student-verify/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=body-sheerid-guide) / [Gemini 最新认证教程](https://gptwelfare.com/guides/gemini-student-guide/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=body-gemini-guide)；若不想折腾学生资格，可直接核对现货 [Gemini 日区本人直充（¥50起）](https://goodshopit.online/products/google-ai-jp?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=body-google-ai-jp) / [Gemini 美区本人直充（¥50起）](https://goodshopit.online/products/google-ai-us?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=body-google-ai-us)，卡手机验证可配 [Google 一次性接码（¥3）](https://goodshopit.online/products/goodshop-google-sms-once?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=body-google-sms)（实时价格与库存以页面为准）。
- 如实填写姓名、出生日期与邮箱等信息，点击 **「验证我的学生身份」** 进入下一步上传页面。
- **异常提示**：如果点击后直接弹出红色错误或提示“此优惠不可用/无法验证”，通常说明当前账号已不具备活动资格或触发了环境风控，建议更换干净节点或换号重试。

<img width="1024" height="570" alt="media_1795238769784_de202764" src="https://github.com/user-attachments/assets/7e791f51-07cc-4080-a26e-382df47df70a" />


### 2.2 准备并上传学籍证明

常见通过途径有两种：

1. **自行通过学信网材料申请（实测路线）**：
   - 打开 [学信网页面](https://www.chsi.com.cn/) 查询自己的学籍信息。
   - **真实在校生**：在读时间已在有效期内，直接按真实信息截图提交即可，**无需修改日期**。
   - **已毕业/非在校**：按 `F12` 打开浏览器控制台，定位入学日期与离校/预计毕业日期，将时间修改为在读区间（例如 `2026-2030 年`，状态保持 `在籍`），再截图上传，一般约 30 分钟左右出结果。
   - **截图范围建议**：截取包含**本人照片、学校名称、学籍状态及修改后的入学/离校日期**在内的报告主体即可，底部的验证二维码可裁剪不截。

![学信网学籍日期示例图（入学 2026 年 - 离校 2030 年，状态在籍）](https://cdn3.ldstatic.com/original/4X/8/f/d/8fdad90e5b7362759477280bd9b31ee91bb1552b.png)

2. **其他途径**：推荐加入频道 [https://t.me/goodshop58888](https://t.me/goodshop58888) 获取购买代过，或某鱼/某卡网代过；社区反馈也有用 AI/PS 制作证明材料通过的案例（注意 AI 生成图若含隐形水印或秒拒，重新提交通常会触发人工审核，或可补传学生证/校园卡等辅助材料）。

---

## 第三步：切换日本节点与日本地址，解锁日区约 30 元（JP¥720/月）优惠

学生认证通过后，默认地区价格通常为 `$8.99/月`；切换为**日本节点 + 日本地址**后，可将价格降为 **JP¥720/月（折合人民币约 30 元，不到 5 美元）**。

### 3.1 设置 Google 账号日本地址

1. 打开 [Google 账号地址管理页面](https://myaccount.google.com/addressbook?utm_source=payments-center&utm_medium=addresses)。
2. 添加一个日本地址（可借助 AI 生成一个规范的东京邮编与地址，例如邮编 `150-0001`），确保账号内**有且只有日本地址**。
3. **重点排错**：如果已开了日本节点、也在地址簿填了日本地址，但结账仍显示 `$8.99/月`，请检查 Google Pay / 付款中心中是否残留了其他国家（如美区、港区）的旧付款资料，只保留日本区付款资料后刷新重试。

![Google 账号地址管理页（仅保留日本法定地址）](https://cdn3.ldstatic.com/original/4X/d/1/5/d1535ab857883f20bee10b61b45e462899a73770.png)

> [!TIP]
> **梯子质量非常关键**：同为日本节点，被滥用严重的节点可能无法正常拉起日区优惠或新号注册失败，建议优先选择干净稳定的日本节点。另可参考社区内的免日本节点备选思路：[开日区Gemini Pro30元教程，可不用日本节点。可续费4年](https://linux.do/t/topic/3205988)。

### 3.2 确认大学生专属优惠方案（三档对比）

环境生效后，进入「大学生专属优惠」页面可以看到日区共提供三档方案（最长可享 4 年，可随时取消）：

| 方案名称 | 优惠价格 | 原价参考 | 核心权益 |
| :--- | :--- | :--- | :--- |
| **Google AI Plus** | **JP¥0/月**（12 个月免费） | JP¥725/月 | 400 GB 存储空间、基础 Gemini 与 Notebook 权限（12 个月后恢复原价 JP¥725/月） |
| **Google AI Pro**（推荐） | **JP¥720/月**（75% 优惠，最长 4 年） | JP¥2,900/月 | **5 TB 存储空间**、Pro 高级研究与备考权限（附带 YouTube Lite 权益，试用期结束后恢复 JP¥2,900/月） |
| **Google AI Pro 含 YouTube Premium** | **JP¥1,280/月**（69% 优惠，最长 4 年） | JP¥4,180/月 | 5 TB 存储空间 + 完整 **YouTube Premium**（试用期结束后恢复 JP¥2,900/月） |

<img width="1024" height="570" alt="media_1795238779598_97a8af9d" src="https://github.com/user-attachments/assets/1e7ed1a2-dea8-4f90-a878-7d7fb2660ef7" />


选择中间一档 **Google AI Pro（JP¥720/月）** 点击「获取学生优惠」即可。

---

## 第四步：绑卡支付与防续费提醒

- **支付方式实测**：使用**招商银行万事达（Mastercard）**直接绑卡支付，扣款/预授权冻结 **30.18 元人民币（JPY 720.0）**，开通成功后方案页会显示当前方案为 `Google AI Pro (5 TB) — JP¥720/月`。
- **防反薅提醒**：如果只打算阶段性使用，或担心优惠到期后按原价 `JP¥2,900/月` 自动扣款，订阅生效后可随时在 Google One / Google Play 订阅管理中**取消自动续费**（已付周期的权益仍会保留至到期日）。

![订阅成功后的当前方案确认页（Google AI Pro 5 TB，JP¥720/月）](https://cdn3.ldstatic.com/original/4X/9/a/0/9a0bec8f763d2b89965b887a87c821c936ec9353.png)

---

## 第五步：日常使用、地区关联设置与模型说明

很多人容易把“代理 IP”、“付款地址”和“账号关联地区”混为一谈，其实三者作用不同：

1. **Web 端对话看「梯子 IP」**：
   只要当前代理 IP 处于 Gemini 支持的非受限地区，即可直接打开 [Google Gemini Web](https://gemini.google.com/app) 使用。
2. **Antigravity（agy）使用看「账号隐私关联地区」**：
   如果账号当前关联地区（如中国）在 `agy` 的受限名单内，需要前往 [Google 账号关联地区页面](https://policies.google.com/country-association-form?pli=1) 提交变更申请，将其修改为梯子 IP 所在且受支持的地区（申请提交后约等待 30 分钟生效），随后即可正常登录使用 [Google Antigravity](https://antigravity.google/download)。
   - **注意区分**：这里的“账号隐私关联地区”不影响前面日区付款（例如下图中关联地区改为了美国伊利诺伊州，依然可以正常享用日区订阅）。

![Google 账号关联国家/地区变更确认通知](https://cdn3.ldstatic.com/original/4X/2/8/4/284a7ebf0beb6cef366739d06b33fb0e82889ab8.png)

3. **额度与封号避坑提醒**：
   - **额度机制**：实测 `agy` 客户端与 Gemini Web 网页端的额度似乎是**分开独立计算**的。
   - **防封号警告**：请仅在官方渠道（如官方 Web 端及 `agy` 客户端）正常使用订阅；**切勿在 `agy` 之外通过第三方中转脚本、非官方客户端或逆向接口调用该订阅额度**，极易触发封号风控。
4. **Pro 当前可选模型参考**：
   - 日常对话：Hydrogen
   - 代码分析：Neon（Carbon 不解锁）
   - 其他可选：Claude 及 Gemini 3.8 Flash 等

---

## 常见卡点 FAQ

<details>
<summary>1. 点进学生认证只看到填写表单，找不到上传学信网截图的地方？</summary>

正常现象。需先将地区选为「台湾」、搜索并选中学校、填写姓名与出生日期并点击「验证我的学生身份」提交后，才会进入上传证明文件的页面。
</details>

<details>
<summary>2. 提交后直接报错提示不可用怎么办？</summary>

通常意味着该 Google 账号已失去活动资格或被节点风控拦截，建议切换干净节点或更换另一个 Google 账号重新申请。
</details>

<details>
<summary>3. 已经挂了日本节点也改了日本地址，为什么结账还是显示 $8.99？</summary>

大概率是 Google Pay 付款资料中仍保留了美区或其他地区的付款档案。请进入 Google 付款中心核对付款资料国家/地区，清理多余国家的付款资料后再刷新优惠页面；另外页面仍显示英文属于正常现象，不影响日区折扣判定。
</details>

<details>
<summary>4. 提交学信网截图后被秒拒或要求补传材料怎么办？</summary>

秒拒一般是自动机审未通过，重新提交一次通常会转入人工审核；若提示材料不足，可补传学生证/校园卡等辅助证明提高通过率。
</details>

---

## 延伸阅读与配套开源仓库

- **Gemini 持续更新指南**：[Gemini 学生认证与日区 Antigravity 教程（AI 福利站）](https://gptwelfare.com/guides/gemini-student-guide/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=footer-gemini-guide) ｜ [Gemini 日/美区直充核对（GoodShopit）](https://goodshopit.online/categories/gemini?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=footer-gemini-cat)
- **ChatGPT Plus / Codex 充值指南**：[Codex 怎么充值（2026 完整教程 · Plus/Pro、点数与 API · AI 福利站）](https://gptwelfare.com/guides/codex-recharge/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=footer-codex-recharge) ｜ [GPT 怎么充值（2026 国内避坑与苹果礼品卡教程 · AI 福利站）](https://gptwelfare.com/guides/gpt-recharge/?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=footer-gpt-recharge) ｜ [GPT & Codex 现货分类页（GoodShopit）](https://goodshopit.online/categories/gpt-recharge?utm_source=github&utm_medium=readme&utm_campaign=gemini-jp-guide&utm_content=footer-gpt-cat)
- **AI 编程终端三合一环境体检（Codex / Claude Code / Gemini CLI）**：[betterzhu6-glitch/ai-cli-env-doctor](https://github.com/betterzhu6-glitch/ai-cli-env-doctor)（一键排查 `403`、`ETIMEDOUT`、代理未继承、Key 冲突与 IPv6 泄漏）
- **OpenAI Codex 登录与过手机验证工具**：[betterzhu6-glitch/codex-login-troubleshooter](https://github.com/betterzhu6-glitch/codex-login-troubleshooter)（7 项一键自检脚本 + 接码避坑）
- **Codex CLI 环境变量冲突与计费排坑**：[betterzhu6-glitch/codex-cli-setup-and-billing-guide-zh](https://github.com/betterzhu6-glitch/codex-cli-setup-and-billing-guide-zh) ｜ [在线文档页：2026 GPT & Codex 怎么充值指南](https://betterzhu6-glitch.github.io/codex-cli-setup-and-billing-guide-zh/)（排查 `insufficient_quota`、`Your card was declined` 与 `add-phone`）
- **社区图文专栏（知乎 / 腾讯云 / CSDN / 掘金）**：[知乎：2026 国内 GPT 怎么充值不踩坑与 4 条防封红线](https://zhuanlan.zhihu.com/p/2119950981580571862) ｜ [知乎：Plus 与 Codex 计费边界](https://zhuanlan.zhihu.com/p/2117437100450752411) ｜ [腾讯云：GPT 充值与拒付排查](https://cloud.tencent.com/developer/article/2821724) ｜ [腾讯云：Codex 计费排坑](https://cloud.tencent.com/developer/article/2815527) ｜ [CSDN：AI CLI 401/403/429 排错全指南](https://blog.csdn.net/qq_60901210/article/details/173005885) ｜ [掘金：Codex CLI 429/1455 排查实测](https://juejin.cn/post/7723080415805112339)
