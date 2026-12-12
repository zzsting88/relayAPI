# AI API中转站推荐与评测

## 写在前面的话

如果需要自己隐私, 可以参考订阅一个自己的AI API. https://github.com/hvoyai/chinaGPTClaude

弄完之后, 挂个机场, 用codex, 不管是写电脑, 还是聊天,或者日常很多事情(譬如给照片打个水印, 写个文章)都很方便.
基本上够自己用了.

如果实在嫌麻烦, 找一些排名靠前的中转站, 少充点钱试试, 也不是不行.

追求效果的, 可以上Claude, 效果好一些, 价格要贵很多. 选Claude就要认真看下下面的推荐文章. 一般来说,价格太便宜的,要不是掺水, 要不是不稳定,要不是收费有坑, 选择的时候还是要注意点 不要光看价格.


现在国内可以用的东西也是越来越多了, https://github.com/hvoyai/awesome-free-token 这个仓库里, 可以找到一些免费的羊毛, 我们也会定期更新. 

----

我们先在国内想要安心的使用最先进的AI API 真是太难了. 国外官方的AI不仅价格贵, 而且经常被误封账号, 就会误事.

选择一个好的中转站不容易, 要看下面的这些点

1. 最重要的是稳定，如果它自己经常宕机或延迟极高，那不仅没省事反而耽误事. 所以要优先买那些信誉好,运行时间长, 最好有群的站
2. 第二个是速度. 一个站点如果返回速度过慢, 用起来会难受死.
3. 模型的覆盖性: 一个好的中转站应该让你一站式调用全球顶尖模型, 最好能尽快上官方的最新模型.
4. 中转站的收费有很多问题. 很多站看起来价格低, 实际运行起来价格很高. Token计数, 或者价格费率, 都是造成价格不同的很重要原因. 另外站点最好要有清晰的账单, 否则将来哪一天突然账单异常了,都查不到原因. 也要警惕价格异常便宜的模型, 大概率是拿着GLM Deepseek这种低价国产模型代替高价的国外模型.
5. 每个站都有跑路的危险, 优先选择企业运营的站点. 还有看他们客服响应问题的速度, 站点速率波动时有没有通知这些.
6. 注意隐形的点, 无量站比较容易做文档的就是缓存价格和缓存命中率. 正常来说, 缓存价格应该是10%左右, 但是有些站会多收点, 15%, 还有黑心站收30%.

为了解决下面的问题, 我对使用过的中转站做一个评价.

在所有使用之前, 切记一点, 这个行业不稳定, 不要大额充值, 用多少充多少.

站点的价格更新太快了. 我努力让这些价格是准确的.

下文推荐站点的模型价格于2026年12月9日核对，对应文中所列分组；活动门槛和长上下文等适用条件，以站点当前说明为准。

[禾维AI](https://hvoyai.com/) 现在上面增加排行, 有后台不停检测端口, 并且更新实时价格, 可以从排行榜上挑选合适的中转站

至于具体的检测代码, 已经不开源了. 

![banner](pic/banner.png)

btw: 希望能加入评测的中转站站长, 请来[contactUs](https://www.hvoyai.com/contact)提交您的站信息吧.

## 中转站月度报告

- [2026 年 11 月中转站报告](reports/relay-monthly-2026-11.zh-CN.md)

## 推荐的

### [ToTokens](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Ftotokens.cc%2Fregister&name=ToTokens&source=git)
这个站成立于2026年2月，支持Gpt、Claude、Grok、Gemini等主流模型，客服和技术支持服务效率体验下来都很不错。

模型价格都挺实惠，兼顾了性价比和稳定性。claude系列分组的Opus 5.5价格是¥1.6(进)8(出)/一百万Token；gpt系列分组的GPT 6.2 Astra是¥0.88(进)4.4(出)/一百万Token，GPT 6 Astra是¥1.1(进)5.5(出)/一百万Token，GPT 6.2 Sol是¥0.22(进)1.1(出)/一百万Token。

他们还针对专用分组做了容灾与秒级故障转移，实测下来，高峰期大部分站卡的时候，他们家也还稳定的。另外注意到他们还有一个科研分组，这个分组多轮测试下来，都是满智商，追求极致稳定的可以关注下这个分组。

总体来说，性价比比较高。企业和中转站联系会有专属倍率优惠，10元起充可以小额测试一下试试。

### [云渡](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fyundu.lol%2Fregister&name=%E4%BA%91%E6%B8%A1&source=git)
云渡主要提供 GPT、Claude 等主流模型的接入服务，模型和优质渠道更新都比较及时，整体价格也挺有竞争力的。价格方面，cc-特惠分组的Opus 5.5约为¥2(进)10(出)/一百万Token；Codex-福利组的GPT 6.2 Astra约为¥0.8(进)4.4(出)/一百万Token，GPT 6 Astra约为¥1.1(进)6.4(出)/一百万Token，GPT 6.2 Sol约为¥0.2(进)1.2(出)/一百万Token；deepseek-特惠分组的DeepSeek V4.1 Flash约为¥0.01(进)0.07(出)/一百万Token。GPT Pro系列也有对应的高质量分组，模型推理和代码能力表现都值得关注，适合对模型能力有一定要求、同时又想控制使用成本的开发者。

Claude分组选择也比较丰富，提供稳定组、微注组和顶级组，可以根据自己需求灵活选择。其中 Claude Opus 5.5 性价比不错。

客服和售后体验也很流畅，整体体验很好，可以小额充值跑一下真实场景试试。

### [Modelflare](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Forigin.modelflare.dev%2Fsign-up%3Futm_source%3Dhvoyai%26utm_medium%3Dfree&name=Modelflare&source=git)
这个站点由美国 LLC 主体 Havenbyte LLC 运营，支持 GPT、Claude、Gemini、Grok 等主流模型和常用兼容协议；同时还支持多达 40 多种图片及视频模型。API Key 可以配置有序回退，调用记录可查看 Token、延迟、状态和实际成本。缓存补偿也是一个这个站的一个亮点。部分 OpenAI 价格优先、稳定和高级分组提供每日 65%、75%、85% 的缓存命中率保障；符合条件的请求如果未达到目标，平台会补偿差额，结算后可在用量看板查看。

这家站有充值解锁优惠：单笔充值 US$50 可解锁claude-first-topup分组，Opus 5.5价格约为¥2.66(进)13.28(出)/一百万Token；单笔充值 US$20 可解锁openai-first-topup分组，GPT 6.2 Astra约为¥0.80(进)3.98(出)/一百万Token，GPT 6 Astra约为¥1(进)4.98(出)/一百万Token，GPT 6.2 Sol约为¥0.20(进)1(出)/一百万Token，这三项GPT报价均适用于上下文不超过272K的请求。另外，deepseek-award分组的DeepSeek V4.1 Flash是¥0.7(进)2.8(出)/一百万Token。具体解锁条件和适用范围以站内活动页面为准。

推荐小额先试一下，觉得不错的话再参加他们的充值解锁特惠分组的活动，以降低长期使用的成本，很合算哦。

### [88API Token聚合平台](https://www.hvoyai.com/relaySite?target=https%3A%2F%2F88api.ai%2Fsign-up%3Faff%3DPO46&name=88API%20Token%E8%81%9A%E5%90%88%E5%B9%B3%E5%8F%B0&source=git)
88API 由在香港依法注册的企业【88 DIGITAL TECHNOLOGY LIMITED】运营。这家的各种模型都很齐全，上新的速度也比较快，代码模型、视频模型覆盖的新老型号和渠道都挺全的，想用这家的应该都可以找到自己需要的型号。

需要用多模型、又想更加方便不跑多家中转站的用户，可以去他家看看。

### [灵算](https://www.hvoyai.com/relaySite?id=39980&name=%E7%81%B5%E7%AE%97&source=git)
灵算这个站我自己试了一段时间后感觉还挺适合开发者直接拿来干活的，GPT 系列价格挺有优势的，目前有特惠分组，和vip不降智分组能过鹈鹕自行车测试等等特色分组。实际用下来，稳定性方面我也比较满意，接口响应比较稳。

价格方面，cc-max-满血分组的Opus 5.5是¥4(进)20(出)/一百万Token；gpt-特惠分组的GPT 6.2 Astra是¥0.9(进)4.8(出)/一百万Token，GPT 6 Astra是¥1.2(进)6(出)/一百万Token，GPT 6.2 Sol是¥0.2(进)1.2(出)/一百万Token；DeepSeek-官key分组的DeepSeek V4.1 Flash是¥0.1(进)0.7(出)/一百万Token。

生图方面也支持GPT Image 2，可以用来做文章配图、产品图草稿、封面图或者一些轻量设计需求。

如果想找一个便宜且稳定性也不错的GPT站，可以试试这家。

### [9527code](https://www.hvoyai.com/relaySite?id=39937&name=9527code&source=git)
9527code是2025年12月就成立的一家站点，稳定性和真实性方面的口碑不错，号称是若发现模型降级、套壳或掺水，经核实，假一赔十。去试了一下售后流程，客服响应很快，用起来比较省心。

价格的话，除了按量计费，还提供月套餐，月套餐倍率更低；他们也经常举办用户互动方面活动，还时常给新/老用户推出活动专属福利、特惠分组、赠送额度，对于追求稳定性并计划长期使用的用户会更加划算。可以关注一下这家站的公告和平台活动，赶上的时候还挺合适的。

### [AIpipe](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Faipipe.pro%2F&name=AIpipe&source=git)
AIpipe支持GPT、Claude、Gemini、Grok、DeepSeek等主流模型，也有GPT Image等图片模型，平时既要编程又有生图需求的，可以在这家一起用。标准渠道的Opus 5.5价格约为¥1.31(进)6.53(出)/一百万Token，GPT 6.2 Astra约为¥1.63(进)8.16(出)/一百万Token，GPT 6 Astra约为¥2.04(进)10.2(出)/一百万Token，GPT 6.2 Sol约为¥0.408(进)2.04(出)/一百万Token，DeepSeek V4.1 Flash约为¥0.7(进)2.8(出)/一百万Token。

这个站提供逐笔用量、延迟和费用记录，也有Codex、Claude Code等工具的配置指引，接入和核对成本比较方便，可以先拿常用模型小额测试一下。

### [速蹬](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fsudeng.cc%2Fregister&name=%E9%80%9F%E8%B9%AC&source=git)
这个站支持 OpenAI、Claude等主流模型，提供文本对话、代码生成、图像生成及多模态能力。

1比1充值，微信、支付宝、对公转账都支持，号称不满意随时包退，也支持国内开票，做的还蛮完善的，可以小额充值试试。

### [ZNB.ai](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fznbcode.com%2Fregister&name=ZNB.ai&source=git)
这个站接入的模型还挺多的，GPT、Claude、主流国产模型都有，这家特惠分组不限量价格很实惠：znb-claude-特惠组的Opus 5.5是¥0.6(进)3(出)/一百万Token；znb-gpt-特惠组的GPT 6.2 Astra是¥0.56(进)2.8(出)/一百万Token，GPT 6 Astra是¥0.7(进)3.5(出)/一百万Token，GPT 6.2 Sol是¥0.14(进)0.7(出)/一百万Token；znb-deepseek-特惠组的DeepSeek V4.1 Flash是¥0.1(进)0.4(出)/一百万Token。也有Plus\Pro\官key等分组，选择还挺多的。模型质量和价格都还不错。

充值方式支持的比较灵活，可以小额充值试一下。

### [SudoCode](https://www.hvoyai.com/relaySite?id=40095&name=SudoCode&source=git)
看名字就知道是一个专门编程的站点.
这是一个 2026 年刚成立的站, 站点对于模型支持非常快速. 新的模型基本第一时间就能上线.

模型方面，CC-MAX分组的Opus 5.5是¥4(进)20(出)/一百万Token；Codex-Plus分组的GPT 6.2 Astra是¥1.6(进)8(出)/一百万Token，GPT 6 Astra是¥2(进)10(出)/一百万Token，GPT 6.2 Sol是¥0.4(进)2(出)/一百万Token；Deepseek分组的DeepSeek V4.1 Flash是¥0.6(进)2.4(出)/一百万Token，价格都还不错。

网站支持退款, 可以开发票.

### [ToolCode](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Ftoolcode.top%2Fregister%3Futm_source%3Dhvoyai%26utm_medium%3Dfree&name=ToolCode&source=git)
ToolCode是2025年12月上线的站点，主打GPT系列和Claude系列，也支持Kimi-K3、gpt-image-2生图、Gemini和Grok等。这个站有不少企业客户，追求稳定的用户可以使用它的纯享分组，追求性价比的用户可以使用它的优惠分组，CC-高缓存分组的Opus 5.5价格约为¥2(进)10(出)/一百万Token；Codex狂欢福利分组的GPT 6.2 Astra约为¥0.9(进)4.9(出)/一百万Token，GPT 6 Astra约为¥1.2(进)6.2(出)/一百万Token，GPT 6.2 Sol约为¥0.2(进)1.2(出)/一百万Token；DeepSeek-官Key分组的DeepSeek V4.1 Flash约为¥0.6(进)2.4(出)/一百万Token。

追求卓越的客户还提供了科研不降智分组，多一个选择。

站内充值现在还有优惠，企业客户还可单独联系客户获取独家优惠，均支持退款。综合性价比很不错。

### [灵珑AI](https://www.hvoyai.com/relaySite?id=40851&name=%E7%81%B5%E7%8F%91AI&source=git)

这家主打自建GPT Pro号池，目前有GPT-Fast和GPT-Ultrafast企业专线等分组。Claude Ccmax满血微注入分组的Opus 5.5是¥5.2(进)26(出)/一百万Token；GPT-Fast-90缓存-高tps分组的GPT 6.2 Astra是¥1.2(进)6(出)/一百万Token，GPT 6 Astra是¥1.5(进)7.5(出)/一百万Token，GPT 6.2 Sol是¥0.3(进)1.5(出)/一百万Token；国模-官转分组的DeepSeek V4.1 Flash是¥1(进)4(出)/一百万Token。

对号池和线路有要求的，可以把Fast组与企业专线组分别测一下，再决定用哪个。

### [词易](https://www.hvoyai.com/relaySite?id=40001&name=%E8%AF%8D%E6%98%93&source=git)

词易主要做GPT接口和绘图能力聚合，GPT的入门价格比较实惠，Claude也有不同渠道。

cc-max-代分组的Opus 5.5是¥4.8(进)24(出)/一百万Token；“GPT 全系不降智｜高缓存 · 免费fast及Ultrafast加速”分组的GPT 6.2 Astra是¥0.9(进)4.8(出)/一百万Token，GPT 6 Astra是¥1.2(进)6(出)/一百万Token，GPT 6.2 Sol是¥0.2(进)1.2(出)/一百万Token；官转 - Deepseek分组的DeepSeek V4.1 Flash是¥0.3(进)1.5(出)/一百万Token。除了日常编程，也能在同一个站里调用图片模型，分组选择比较多。

### [合聚API](https://www.hvoyai.com/relaySite?id=40788&name=%E5%90%88%E8%81%9AAPI&source=git)

合聚API支持GPT、Claude、Gemini等主流模型，按量计费，价格页和运行状态都可以公开查看，支持微信、支付宝充值。

Claude Max分组的Opus 5.5是¥5.2(进)26(出)/一百万Token；GPT Pro Max分组的GPT 6.2 Astra是¥1.6(进)8(出)/一百万Token，GPT 6 Astra是¥2(进)10(出)/一百万Token，GPT 6.2 Sol是¥0.4(进)2(出)/一百万Token；DeepSeek分组的DeepSeek V4.1 Flash是¥1.5(进)6(出)/一百万Token。需要集中使用几家主流模型的，可以关注一下。

### [Top-API](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fapi-top.com%2Fsign-up&name=Top-API&source=git)
Top-API支持GPT、Claude、Gemini、Grok 等主流模型，也接入了 GPT Image 2、Nano Banana 2等图片模型，覆盖对话、编程、生图和多模态场景。

分组设置得比较详细，GPT有Codex福利、GPT-Pro和企业级等选择，Claude也有福利、Max和企业级等渠道，可以按预算和使用场景选择。平台提供多节点路由、健康检测和故障切换，日常开发或批量调用时可以根据需求选择不同模型和分组，密钥隔离、额度限制、调用日志、用量统计和成本记录等功能也比较齐全。

支持对公和开具发票，现在新用户可以领取 2 元试用额度，可以先用试用额度跑一下自己的实际场景，再决定是否长期使用。

### [Buytoken](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fbuytoken.work%2Fsign-up&name=Buytoken&source=git)
Buytoken成立于2025年，是由美国GIMMITK INC为主体来运营的，之前重点服务于企业，从2026年开始进入C端市场，提供 Claude、GPT、Gemini、DeepSeek、GLM、Kimi 等主流模型的 API接入，可以对公开票，支持退款，响应也很及时。

稳定性方面做的还是比较完善的，当前该站注册可提供1元试用金，可以先试用下再决定是否充值。

### [幻灵AI](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fapi.huanling.icu%2Fregister&name=%E5%B9%BB%E7%81%B5AI&source=git)
这个站现在有个新用户2刀试用福利，说是加他们qq群找群主可以领取，有兴趣的用户可以加他们的群了解一下，由于站点活动变化比较快，具体的活动请以站点为准哈。

然后这个站账号安全做的还不错，支持2fa双因素验证，建议用的时候可以开启一下，尤其大额充值的用户。

### [吉吉不降智AI](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fwww.jiji.cc%2Fregister&name=%E5%90%89%E5%90%89%E4%B8%8D%E9%99%8D%E6%99%BAAI&source=git)
这家号称是主打全系列不降智，然后客服体验比较好，从选分组、配工具，客服都可以一对一指导。

他们家支持对公付款，需要发票的用户比较方便，他们家支持免费自助开票，整体使用流程已经比较自动化，会很流畅。

有这方面需求的用户可以先小额充值试试。

### [aiaimark](https://www.hvoyai.com/relaySite?id=40605&name=aiaimark&source=git)

aiaimark目前比较侧重OpenAI系列，GPT有活动、特价、稳定和官方等不同通道。Claude优惠分组的Opus 5.5是¥6(进)30(出)/一百万Token；节日限时优惠通道的GPT 6.2 Astra是¥0.8(进)4(出)/一百万Token，GPT 6 Astra是¥1(进)5(出)/一百万Token，GPT 6.2 Sol是¥0.2(进)1(出)/一百万Token；Deepseek分组的DeepSeek V4.1 Flash是¥0.6(进)2.4(出)/一百万Token。

活动通道的价格比较好看，不过属于限时优惠，使用前留意一下站内公告和当前价格。

### [CodeKey](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fcodekey.ai%2Fregister&name=CodeKey&source=git)
CodeKey的分组选择挺多，除了GPT、Claude，也支持Gemini、DeepSeek等模型。CCMAX纯血Max20渠道的Opus 5.5是¥4(进)20(出)/一百万Token；Codex特惠分组的GPT 6.2 Astra是¥0.32(进)1.6(出)/一百万Token，GPT 6 Astra是¥0.4(进)2(出)/一百万Token，GPT 6.2 Sol是¥0.08(进)0.4(出)/一百万Token；DeepSeek特惠福利分组的DeepSeek V4.1 Flash是¥0.14(进)0.56(出)/一百万Token。

除了特惠分组，还有稳定渠道、Pro号池和官Key等选择。不同渠道的价格差别比较大，选的时候注意看清分组，调用用量和费用也可以在后台查看。

### [sidrune](https://www.hvoyai.com/relaySite?id=40150&name=sidrune&source=git)

sidrune的线路分得比较细，除了GPT、Claude，也支持Grok和一些主流国产模型，按量余额和订阅套餐都有。Claude-Max-cc分组的Opus 5.5是¥4(进)20(出)/一百万Token；GPT-Pro分组的GPT 6.2 Astra是¥1.6(进)8(出)/一百万Token，GPT 6 Astra是¥2(进)10(出)/一百万Token，GPT 6.2 Sol是¥0.4(进)2(出)/一百万Token；Deepseek分组的DeepSeek V4.1 Flash是¥0.5(进)2(出)/一百万Token。

模型、线路和费用可以在模型广场及工作台里查看，方便经常切换模型的用户管理用量。

### [悟空API](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fwkapi.pro%2Fregister&name=%E6%82%9F%E7%A9%BAAPI&source=git)
支持GPT、Claude等主流模型，分组分得挺细，有Kiro、Max、企业等分组。

价格方面，claude-max分组的Opus 5.5是¥5.2(进)26(出)/一百万Token；gpt-特价分组的GPT 6.2 Astra是¥0.48(进)2.4(出)/一百万Token，GPT 6 Astra是¥0.6(进)3(出)/一百万Token，GPT 6.2 Sol是¥0.12(进)0.6(出)/一百万Token；官转-deepseek分组的DeepSeek V4.1 Flash是¥0.38(进)1.52(出)/一百万Token。

充值的话是1元充站内1刀额度，可以小额充值先测试下再决定要不要长期用。

### [FluxToken](https://www.hvoyai.com/relaySite?id=40761&name=FluxToken&source=git)

FluxToken的Claude有Kiro、Max等渠道，GPT也分了福利、惠享、稳享和尊享等档位，预算不同可以选不同分组。Claude Max稳享组的Opus 5.5是¥4(进)20(出)/一百万Token；Codex Pro500尊享组的GPT 6.2 Astra是¥1.6(进)8(出)/一百万Token，GPT 6 Astra是¥2(进)10(出)/一百万Token，GPT 6.2 Sol是¥0.4(进)2(出)/一百万Token；Deepseek Flux优惠组的DeepSeek V4.1 Flash是¥0.17(进)0.68(出)/一百万Token。

同一个模型的分组价格差别不小，选的时候注意看清渠道，不要只看最低报价。

### [Yomi API](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fconsole.yomiapi.com%2F&name=Yomi%20API&source=git)
Yomi API主要面向 AI 编程和图片创作用户，支持 GPT、Claude、Gemini、Grok，以及 DeepSeek、GLM、Kimi 等主流模型，可接入 Claude Code、Codex、OpenClaw 等工具。

生图也是他们重点投入的方向，支持 GPT Image、Gemini、Grok 图片模型，涵盖文生图、参考图编辑及部分模型的 4K 输出。除了直接调用，也支持异步生图和任务完成通知，方便接入 Agent，实现编程与图片创作的自动化工作流。

此外他们还提供长期邀请返佣：受邀新用户首笔充值返现 10%，后续每笔返现 5%，收益支持提现，有兴趣的用户可以参与一下。

### [noonoo](https://www.hvoyai.com/relaySite?id=40459&name=noonoo&source=git)

noonoo偏向开发者的多模型统一接入，提供兼容OpenAI的接口，也有调用日志和费用记录，方便接入现有应用或Agent。

默认分组的Opus 5.5约¥2.03(进)10.2(出)/一百万Token，GPT 6.2 Astra约¥4.35(进)21.76(出)/一百万Token，GPT 6 Astra约¥5.44(进)26.52(出)/一百万Token，GPT 6.2 Sol约¥1.09(进)5.44(出)/一百万Token。

这家的GPT报价不算低，可以结合自己主要用的模型来比较成本。

### [云梦](https://www.hvoyai.com/relaySite?id=40736&name=%E4%BA%91%E6%A2%A6&source=git)

云梦的GPT-Pro福利组价格比较低，GPT 6.2 Astra是¥0.48(进)2.4(出)/一百万Token，GPT 6 Astra是¥0.6(进)3(出)/一百万Token，GPT 6.2 Sol是¥0.12(进)0.6(出)/一百万Token。

不过GPT福利组自己也标注了“85%—90%概率不降智”，比较在意模型效果的，建议先拿自己的代码和实际任务测一下，再决定是否长期使用。

### [DragonAPI](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fnewapi.dragon3api.com%2Fsign-up&name=DragonAPI&source=git)
这个站主要面向程序员，支持 GPT、Claude 以及图片和视频模型，模型覆盖比较全面。GPT有特惠、Plus、Pro等分组，Claude也区分Kiro、Max等渠道，可以根据价格和模型效果选择适合自己的分组。

加入他们的社群可以领取 20M Token 试用额度，建议先用赠送额度跑一下自己的实际场景，确认模型效果、接口稳定性和扣费情况后，再决定是否充值。

### [Portdan AI](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fportdan.com%2Fregister&name=Portdan%20AI&source=git)
这个站活动比较多，目前有注册送额度、签到领额度的活动，新用户可以先去他们网站上领取些活动的免费额度，跑一跑自己的实际使用场景，再决定是否继续使用。除了注册和签到活动，站内也会不定期发放额外福利，推出实用的低价资源和特惠活动。

售后也不错，使用过程中的问题反馈与后续跟进都体验不错。

对于希望兼顾价格与使用体验的用户，可以先从赠送额度开始体验一下这个站。

### [智惠API](https://www.hvoyai.com/relaySite?id=40026&name=%E6%99%BA%E6%83%A0API&source=git)
这个站是2026年新开的一个站点，模型比较全，支持 Claude、GPT、Gemini、Grok 等大模型。

ClaudeMax满血分组的Opus 5.5价格是¥5.6(进)28(出)/一百万Token；“GPT-特惠不降智”分组的GPT 6.2 Astra是¥0.6(进)3(出)/一百万Token，GPT 6 Astra是¥0.75(进)3.75(出)/一百万Token，GPT 6.2 Sol是¥0.15(进)0.75(出)/一百万Token；“国模特惠优选组合（福利）”分组的DeepSeek V4.1 Flash是¥0.15(进)0.6(出)/一百万Token。不同渠道的价格不一样，可以按自己的需求选择。

该站最近推出了会员等级计划，根据不同会员等级每次充值享受不同的额外赠送比例，用于奖励忠诚会员，站内消费越久，权益越高。

### [ccgo](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fwww.ccgoai.club%2Fhome&name=ccgo&source=git)
ccgo支持Codex、Claude Code、OpenClaw、Hermes、Cherry Studio 等工具。这家GPT模型支持首字慢速自动补偿，他们页面写的政策是“>10s 减免 20%，>30s 全免”。

“CC MAX满血号池 限制客户端”分组的Opus 5.5是¥6.6(进)33(出)/一百万Token，使用前注意确认客户端限制；Pro20x号池分组的GPT 6.2 Astra是¥2.8(进)14(出)/一百万Token，GPT 6 Astra是¥3.5(进)17.5(出)/一百万Token，GPT 6.2 Sol是¥0.7(进)3.5(出)/一百万Token。具体价格以所选分组为准，后台可查每一笔扣费明细。

新用户可以先注册并小额测试，重点体验接口稳定性、响应速度和实际扣费情况后，再决定是否长期使用。

### [XycAi(星道智能)](https://www.hvoyai.com/relaySite?id=40216&name=XycAi%28%E6%98%9F%E9%81%93%E6%99%BA%E8%83%BD%29&source=git)
这个站号称是有正规大模型备案号和一些正规出海资质的合规对外企业，说是可以解决企业软件安全审查中上家数据合规性问题以及税务问题（有这方面需求的小伙伴请自行和站点核实哈）。

他们支持的模型比较多，GPT、Claude、豆包、DeepSeek、千问、可灵等都有。不同模型和分组的价格有差别，可以先看清对应渠道，再根据自己的用途选择。

### [8sToken](https://www.hvoyai.com/relaySite?target=https%3A%2F%2F8stoken.com%2Fsign-up&name=8sToken&source=git)
这个站比较看重模型原生质量与调用稳定性，强调拒绝降配缩水、多层套壳和公网限速，主打满血官方模型，并搭配企业级私有高速线路与全链路 API 治理。

在意模型原生效果、响应速度和高峰期稳定性的用户，可以先注册并小额测试一下，重点观察实际调用质量、延迟和并发体验，再决定是否长期使用。

### [CheapAI](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fcheapai.info%2Fregister&name=CheapAI&source=git)
这个站是今年的一个新站，主打GPT和Claude模型，价格的话就像他的名字一样追求低价，追求性价比的可以用他的特惠分组折扣倍率很好，追求稳定的话可以选择他的稳定分组或者Pro分组，他们也有官key分组，可以满足不同使用需求的用户。

充值的话支持的支付方式也挺多的，可以前往他们网站看看。

### [hao.ai](https://www.hvoyai.com/relaySite?target=https%3A%2F%2Fhao.ai%2Fzh%3Futm_source%3Dhvoyai%26utm_medium%3Dfree&name=hao.ai&source=git)
这个站已支持GPT、Claude、xAI Grok 等主流模型，并兼容了 OpenAI、Anthropic 等常用协议与SDK。他们还提供模型路由、故障回退、团队管理及完整调用日志，不同模型的价格可以在价格页查看，使用前留意对应模型的计费标准。

发展很快，用户体量挺大的，可以小额充值试一下。

## 中性

### [aigocode.com](https://www.hvoyai.com/relaySite?id=39782&name=AlGoCode&source=git)
aigocode是一个口碑还不错的APIKEY网站, 目前没有发现用低价模型代替高级模型的情况. 我自己用的这段时间稳定性还行. 模型方面只有Claude, GPT和 Gemini，网站支持月卡套餐. 目前最低的套餐是4周399人民币, 也就是100人民币每周, 对应的额度是110元每周. 算是不便宜的. 稳定性偶尔会有波动.


### OpenRouter.ai
在所有的网站里, 是OpenRouter最先开始这个模式的

一个API可以使用多个模型,  最新的GPT API, Anthropic API, Gemini , 国内的DeepSeek, Kimi, MiniMax都可以第一时间使用.

不过现在国内的信用卡也已经用不了Claude, GPT这些接口了, 这个网站不再太适合我们

稳定性非常不错,  而且都是原厂模型, 直接使用就行. 

缺点是价格比较贵, 很多情况下比原厂价格还要贵5%. 



### 哈基米
也是一个玩酒馆朋友比较常用的网站.

网站是按照1:200进行充值.

支持的模型很多, Claude, Deepseek, Gemini, Minimax, Kimi, GPT 这些都支持.

可以按量, 也可以按次计费.

特价的按次的Opus4.6 有0.06人民币/次的(掺水严重),  0.15元/次的(掺水), 其他价格的可以大家自己试试.

按量的Sonnet4.6 价格是人民币¥1.5(进)7.5(出)/一百万Token, 是掺水的.
按量的Opus4.6 价格是¥2.5(进)12.5(出)/一百万Token, 也是掺水的.


### Ekan8
支持Gemini和Claude

Claude 只支持Opus4.6, 可以按次也可以按量.
按量的Opus4.6 thinking 还有100万上下文的Opus4.6 价格是人民币¥3.5(进)17.5(出)/一百万Token, 这个价格也还行.

~按次的Opus4.6 价格是每次0.15人民币, 100万上下文. 这个接口确实很少掺水, 值得这个价格. ~

2026-4-13更新: 最近接口质量不太行了

这个站的接口质量是我测过的"酒馆"站里, 质量和价格比最高的.

Gemini3.1 Pro都是按次的, 每次4分钱.


### [GoodPut AI](https://goodputai.cn/)
GoodPut AI 是杭州词元之芯科技有限公司旗下的大模型 API 平台，主打**自建国产算力与高性价比的 GLM-5.3、MiniMax H3**。自有加速卡集群承载模型推理，自主优化推理与调度、控制服务成本；GLM-5.3 和 H3 均标注为自营算力供给。[官网](https://goodputai.cn/)可查看平台介绍与模型价格。

价格是这家站的重点（以下为 2026-10-27 公开优惠价，折扣相对页面列示原价）：

- **[GLM-5.3](https://goodputai.cn/models/z-ai/glm-5.3)：限时五折，输入 ¥4、输出 ¥14、缓存读取 ¥1 / 百万 Token**，页面原价分别为 ¥8、¥28、¥2。支持 1M 上下文、深度思考、工具调用和结构化输出，适合 AI 编程、Agent 与长文档处理；兼容 OpenAI / Anthropic 协议，可接入 Claude Code、Codex CLI 等工具。
- **[MiniMax H3](https://goodputai.cn/models/minimax/h3)：限时 ¥0.09 / 秒，为页面原价 ¥0.50 / 秒的 1.8 折**。支持文生视频、图生视频和参考生视频，输出 768P，默认生成带声音的视频；按成功生成的视频时长计费，生成失败不计费。

一个 API Key 可调用上述模型及平台其它模型，按人民币用量计费，支持支付宝、微信支付和企业对公转账。优惠期限与实际价格以模型详情页为准。

官网：https://goodputai.cn/ · [接入文档](https://goodputai.cn/docs) · OpenAI 兼容 Base URL：`https://api.goodputai.cn/v1`。

## 不推荐的

### 闲鱼上的中转站
试过好几个, 闲鱼上/小红书不知名中转站, 基本要不是模型掺水的特别厉害, 要不就是速度不达标,太看运气了.

而且很多新站真的很不靠谱.  跑路的我都见过几个.
一定要小心.



###  AI派
这也是一个比较新的网站

只支持Claude, Gemini, GPT. 刚开始支持NanoBanan2, 4k文生图

Claude方面, 好玩的是只支持Sonnet4.6和Opus4.6, 其实也是, 与其用4.0那些接口, 还不如用国产的呢.

价格方面, 看起来很便宜

**不过需要注意的是, 这个站的缓存价格比较贵,是0.52倍. (一般网站都是0.1倍). 写代码大量使用缓存, 所以这个站其实很贵**

少充点, 以防跑路.

2026-4-11 更新
这个站最近claude相关接口返回特别慢.使用起来很难受

2026-4-30 更新
最近这个站接口质量不太好, 以及价格上不透明, 不再推荐了.  

有几个用户给我反馈, 说AI派现在接口慢,扣费还贵. 所以大家远离这里.


### 大肘子
大肘子是一个RP友好的中转站

这个站在xhs上讨论很多, 但是接口质量真的很差. 这个站反代的非常明显, 特点是按调用次数收费, 而不是常见的按量收费.

还是远离骂声多的.
