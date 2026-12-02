# AI 中转站月报 · 2026 年 11 月

* 出品：hvoyai.com
* 统计时间：2026-11-01 00:00 至 2026-11-30 23:59（北京时间）
* 数据来源：hvoyai.com 对公开中转站的持续监测、各站公开价格页，以及用户的自助检测。只看大家最常用的热门模型。

---

## 划重点

1. **主流模型都在降价，唯独 Claude Opus 5.5 纹丝不动。** 对比 10 月底，DeepSeek V4.1 Flash 中位价降了 22%，GPT-6.1 Sol 降了 20%，GPT-6 Astra 降了 9%。唯一逆势涨价的是 GPT Image 2，涨了 33%。
2. **新模型反而更便宜。** GPT-6.2 Astra 比上一代 GPT-6 Astra 便宜了 28%，Claude Fable 5.2 比 Fable 5.1 便宜 20%，GPT-6.2 Sol 也比 6.1 Sol 略低一点。
3. **中转站跟进新模型越来越卷。** GPT-6.2 Sol 发布第二天，就有 190 多家站上架了；Claude Fable 5.2 发布三天内，176 家站跟上。
4. **越新的旗舰越不容易踩坑。** GPT-6.2 两个型号的真模型通过率都在 98% 以上，Claude Fable 5.2 也有 95.5%。反倒是大家自己测 Claude Opus 5.5 时，有两成左右不通过——现在选对站比选对模型更关键。
5. **纯数据筛出了一批靠谱站点**：可用率 ≥95%、通过率 ≥98%、价格正常、没异常反馈。OmniaKey 和 Modelflare 在 6 个热门模型上全达标，速蹬也有 5 个达标。

---

## 一、价格：主流模型普遍降价

下表对比10 月最后一周（10-25～10-31） 和 11 月最后一周（11-24～11-30）各模型的中位价（元 / 百万 tokens）。

| 模型 | 10 月最后一周（输入 / 输出） | 11 月最后一周| 价格变化 |
| --- | --- | --- | --- |
| Claude Opus 5.5 | 4.80 / 24.00 | 4.80 / 24.00 | 持平 |
| DeepSeek V4.1 Flash | 0.50 / 1.80 | 0.35 / 1.40 | **−22%** |
| GPT-6.1 Sol | 0.50 / 2.50 | 0.40 / 2.00 | **−20%** |
| GPT-6 Astra | 2.20 / 11.00 | 2.00 / 10.00 | −9% |
| GPT Image 2 | 2.00 / 6.00 | 2.50 / 8.00 | **+33%** |

**本月新模型（11 月最后一周中位价）**

| 模型 | 输入 / 输出 | 对比上一代 |
| --- | --- | --- |
| GPT-6.2 Sol | 0.38 / 1.90 | 比 GPT-6.1 Sol 低 5% |
| GPT-6.2 Astra | 1.44 / 7.20 | 比 GPT-6 Astra 低 28% |
| Claude Fable 5.2 | 9.60 / 48.00 | 比 Claude Fable 5.1 低 20% |
| Gemini 4 Carbon | 1.20 / 6.00 | — |
| Gemini 4 Neon | 1.78 / 8.88 | — |

几个明显的变化：

* **GPT 中端线整体降了一档。** GPT-6.1 Sol 从 2.5 降到 2.0，新出的 6.2 Sol 直接定在 1.9 左右，买新不买旧，完全没溢价。
* **GPT-6.2 Astra 性价比拉满**，比上一代便宜了快三成，是本月降幅最狠的换代。
* **Claude 旗舰价格很硬。** Opus 5.5 一整个月没动过；Fable 5.2 倒是良心，一上来就比 5.1 便宜两成。
* **GPT Image 2 是主流里唯一大涨的**，拿来批量生图的朋友得重新算算账了。

> 提醒一句：如果某个渠道比中位价便宜一大截，大概率是靠特殊分组、限并发或者非官方号源压下来的。便宜不是不能用，但充大钱之前，最好先测一遍。

---

## 二、新模型：谁上架最快

按各站公开价格页第一次出现该模型的日期来算，看看新模型发布后中转站跟进有多快：

| 模型 | 发布日期 | 发布后 1 天 | 3 天 | 7 天 | 截至 11 月底 |
| --- | --- | --- | --- | --- | --- |
| GPT-6.2 Sol | 11-17 | 193 | 234 | 255 | 286 |
| GPT-6.2 Astra | 11-17 | 191 | 232 | 253 | 283 |
| Claude Fable 5.2 | 11-09 | 67 | 176 | 204 | 261 |
| Gemini 4 Carbon | 11-10 | 70 | 112 | 145 | 198 |
| Gemini 4 Neon | 11-18 | 14 | 64 | 113 | 165 |

* **GPT 系基本是“发布即上架”**，第二天就铺开了月底三分之二的量。
* **Claude 和 Gemini 要慢半拍**，一般得 3 到 7 天才陆续铺开，主要卡在渠道拿稳定号源的速度上。

> 经验之谈：新模型刚出的头几天，也是挂羊头卖狗肉最泛滥的时候，光靠肉眼很难分辨。头一周建议只充小钱，测完没问题再切主力。

---

## 三、真实性：你买的到底是不是真模型

我们每天都在给收录站的各个渠道发测试请求，看返回结果对不对得上该模型的特征。下面是 11 月的**通过率**（只算成功返回的请求，直接报错的不算在内）。

| 模型 | 收录站点通过率 | 用户自助检测通过率 | 一句话总结 |
| --- | --- | --- | --- |
| GPT-6.2 Sol | 98.4% | 94.7% | 新模型，基本都是真的 |
| GPT-6.2 Astra | 98.3% | 92.6% | 同上 |
| Claude Fable 5.2 | 95.5% | 84.0% | 比较稳 |
| Claude Opus 5.5 | 93.1% | 78.4% | 收录站稳，但自测两成不过 |
| Gemini 4 Neon | 93.0% | — | 样本少，仅供参考 |
| Gemini 4 Carbon | 91.8% | — | 样本少，仅供参考 |
| GPT-6.1 Sol | 87.8% | 76.5% | 勉强过关 |
| GPT-6 Astra | 87.8% | 72.5% | 勉强过关 |

这张表里有三个门道：

* **“收录站”比“用户自测”靠谱得多**：用户自测里混进了不少没被收录、来路不明的小站，所以通过率明显偏低。挑有持续监测记录的站，踩雷概率小很多。
* **新旗舰反而最干净**：GPT-6.2 和 Claude Fable 5.2 刚出，大家盯得紧，掺假的空间不大。
* **老型号水更深**：GPT-6.1 Sol 和 GPT-6 Astra 在用户自测里，差不多四分之一都不通过，买老型号前更得测一下。

---

## 四、稳定性：可用率与响应速度

**可用率**是请求成功拿到回复的比例；**响应中位数**是成功请求的耗时中位数。

| 模型 | 可用率 | 响应中位数 |
| --- | --- | --- |
| GPT-6.2 Astra | 90.6% | 4.2 s |
| GPT-6.2 Sol | 90.1% | 3.8 s |
| GPT-6.1 Sol | 86.8% | 4.5 s |
| Claude Fable 5.2 | 86.3% | 3.9 s |
| Claude Opus 5.5 | 85.9% | 4.2 s |
| Gemini 4 Carbon | 85.8% | 6.3 s |
| GPT-6 Astra | 85.7% | 4.6 s |
| Gemini 4 Neon | 82.3% | 6.0 s |

按站点来看，11 月有持续监测数据的站里：

* **35%** 可用率在 95% 以上；
* **39%** 在 80%–95% 之间；
* **26%** 连 80% 都不到。

几个直观感受：

* **GPT-6.2 最稳也最快**，可用率过 90%，响应 4 秒上下。
* **Claude 可用率比 GPT-6.2 低了 4 个百分点左右**，生产环境或者重度写代码，最好多备一个站防断流。
* **Gemini 4 最慢**，Carbon 和 Neon 中位数都在 6 秒左右，比 GPT 和 Claude 慢了快一半。
* **站和站之间天差地别**：同一个热门模型，好站能稳在 99% 以上，差站四分之一的请求直接报错。

---

## 五、大家都在用什么

按 hvoyai.com 各模型榜单上，用户点击去中转站的次数排的序：

| 11 月排名 | 模型 | 10 月排名 | 变化 |
| --- | --- | --- | --- |
| 1 | Claude Opus 5.5 | 1 | 持平 |
| 2 | DeepSeek V4.1 Flash | 4 | ↑2 |
| 3 | GPT-6.1 Sol | 2 | ↓1 |
| 4 | GPT-6 Astra | 3 | ↓1 |
| 5 | GPT-6.2 Sol | — | 新上榜 |
| 6 | Claude Fable 5.2 | — | 新上榜 |
| 7 | GPT-6.2 Astra | — | 新上榜 |
| 8 | GPT Image 2 | 5 | ↓3 |
| 9 | Seedance 2.5 | 7 | ↓2 |
| 10 | Gemini 4 Neon | — | 新上榜 |

* **Claude Opus 5.5 稳坐第一**，写代码依然是中转站最大的基本盘。
* **DeepSeek V4.1 Flash 冲到第二**，又便宜又快，这个月还降了 22%，大批量跑任务的首选。
* **GPT-6.2 两个型号上线才两周就进了前 7**，大家换代非常积极。
* **Claude Sonnet 5.5 和 GPT-6 Sol 掉出前 10**，流量基本被自家的新款 Fable 5.2 和 GPT-6.2 Sol 吸走了。

---

## 六、中转站 11 月都在发什么公告

统计了 11 月发过公告的站点：

* **约 3/4** 在官宣上新（主要是 GPT-6.2、Claude Fable 5.2、Gemini 4 系列）；
* **约一半** 在搞促销，充值送额度、双十一和黑五折扣满天飞；
* **约 3 成** 发了调价通知，理由清一色是“上游涨价了”；
* **约 1/3** 发过故障或维护公告；
* **近 2 成** 涉及分组下线、停用或者换域名。

> 看到“更换新域名”“迁移新站”这类公告，务必去官方群或原渠道核实一下，最近仿冒钓鱼站不少。

---

## 七、11 月靠谱站点名单

**先说清楚：这份名单纯靠数据规则跑出来，不收一分钱，跟广告、入驻没半毛钱关系。** 只要同时满足下面 5 条就上榜，每个月重新算一遍：

1. 11 月该模型的监测样本足够多；
2. 可用率 ≥ 95%；
3. 一致性通过率 ≥ 98%；
4. 价格正常，没离谱的异常值；
5. 如果用户自测样本多，自测通过率不能低于 80%。

下面每个模型只列达标站里**最便宜的 5 家**，价格是 11 月底该站达标渠道的定价（元 / 百万 tokens）。

**Claude Opus 5.5**（达标站不少，列最便宜的 5 家）

| 站点 | 可用率 | 通过率 | 输入 / 输出 |
| --- | --- | --- | --- |
| [速蹬](https://www.hvoyai.com/relaySite?id=40803&name=%E9%80%9F%E8%B9%AC&source=monthly_report&position=external_entry) | 99.6% | 99.8% | 2.00 / 10.00 |
| [8sToken](https://www.hvoyai.com/relaySite?id=40496&name=8sToken&source=monthly_report&position=external_entry) | 99.4% | 99.8% | 3.60 / 18.00 |
| [GPTEAM](https://www.hvoyai.com/relaySite?id=39923&name=GPTEAM&source=monthly_report&position=external_entry) | 99.5% | 100% | 4.00 / 19.99 |
| [ToTokens](https://www.hvoyai.com/relaySite?id=40583&name=ToTokens&source=monthly_report&position=external_entry) | 97.9% | 100% | 4.60 / 23.00 |
| [破晓](https://www.hvoyai.com/relaySite?id=40850&name=%E7%A0%B4%E6%99%93&source=monthly_report&position=external_entry) | 99.1% | 99.4% | 4.80 / 24.00 |

**Claude Fable 5.2**

| 站点 | 可用率 | 通过率 | 输入 / 输出 |
| --- | --- | --- | --- |
| [8sToken](https://www.hvoyai.com/relaySite?id=40496&name=8sToken&source=monthly_report&position=external_entry) | 99.5% | 99.3% | 7.20 / 36.00 |
| [ToTokens](https://www.hvoyai.com/relaySite?id=40583&name=ToTokens&source=monthly_report&position=external_entry) | 96.2% | 99.7% | 9.20 / 46.00 |
| [Modelflare](https://www.hvoyai.com/relaySite?id=40382&name=Modelflare&source=monthly_report&position=external_entry) | 98.8% | 99.4% | 9.60 / 48.00 |
| [悟空API](https://www.hvoyai.com/relaySite?id=40357&name=%E6%82%9F%E7%A9%BAAPI&source=monthly_report&position=external_entry) | 99.4% | 99.8% | 10.40 / 52.00 |
| [DragToken](https://www.hvoyai.com/relaySite?id=40419&name=DragToken&source=monthly_report&position=external_entry) | 99.3% | 99.8% | 11.20 / 56.00 |

**GPT-6.2 Sol**

| 站点 | 可用率 | 通过率 | 输入 / 输出 |
| --- | --- | --- | --- |
| [memeapi](https://www.hvoyai.com/relaySite?id=40946&name=memeapi&source=monthly_report&position=external_entry) | 98.8% | 98.2% | 0.20 / 1.00 |
| [速蹬](https://www.hvoyai.com/relaySite?id=40803&name=%E9%80%9F%E8%B9%AC&source=monthly_report&position=external_entry) | 99.6% | 99.8% | 0.24 / 1.20 |
| [Smallice AI](https://www.hvoyai.com/relaySite?id=40159&name=Smallice+AI&source=monthly_report&position=external_entry) | 97.0% | 100% | 0.28 / 1.40 |
| [Modelflare](https://www.hvoyai.com/relaySite?id=40382&name=Modelflare&source=monthly_report&position=external_entry) | 99.1% | 100% | 0.30 / 1.50 |
| [CheapRouter](https://www.hvoyai.com/relaySite?id=40882&name=CheapRouter&source=monthly_report&position=external_entry) | 96.5% | 99.8% | 0.30 / 1.50 |

**GPT-6.2 Astra**

| 站点 | 可用率 | 通过率 | 输入 / 输出 |
| --- | --- | --- | --- |
| [速蹬](https://www.hvoyai.com/relaySite?id=40803&name=%E9%80%9F%E8%B9%AC&source=monthly_report&position=external_entry) | 99.3% | 99.6% | 0.96 / 4.80 |
| [Smallice AI](https://www.hvoyai.com/relaySite?id=40159&name=Smallice+AI&source=monthly_report&position=external_entry) | 98.1% | 100% | 1.12 / 5.60 |
| [Modelflare](https://www.hvoyai.com/relaySite?id=40382&name=Modelflare&source=monthly_report&position=external_entry) | 99.1% | 100% | 1.20 / 6.00 |
| [Euzhi](https://www.hvoyai.com/relaySite?id=40048&name=Euzhi&source=monthly_report&position=external_entry) | 95.2% | 99.0% | 1.44 / 7.20 |
| [灵途](https://www.hvoyai.com/relaySite?id=40774&name=%E7%81%B5%E9%80%94&source=monthly_report&position=external_entry) | 99.6% | 100% | 1.48 / 7.40 |

**多个热门模型同时达标的站**（按 6 个主力模型统计）

| 站点 | 达标模型数 | 达标模型 |
| --- | --- | --- |
| [OmniaKey](https://www.hvoyai.com/relaySite?id=40566&name=OmniaKey&source=monthly_report&position=external_entry) | 6 | Opus 5.5、Fable 5.2、GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Sol、GPT-6 Astra |
| [Modelflare](https://www.hvoyai.com/relaySite?id=40382&name=Modelflare&source=monthly_report&position=external_entry) | 6 | 同上 |
| [速蹬](https://www.hvoyai.com/relaySite?id=40803&name=%E9%80%9F%E8%B9%AC&source=monthly_report&position=external_entry) | 5 | Opus 5.5、GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Sol、GPT-6 Astra |
| [BuyToken](https://www.hvoyai.com/relaySite?id=40720&name=BuyToken&source=monthly_report&position=external_entry) | 4 | Opus 5.5、Fable 5.2、GPT-6.2 Sol、GPT-6.2 Astra |
| [Smallice AI](https://www.hvoyai.com/relaySite?id=40159&name=Smallice+AI&source=monthly_report&position=external_entry) | 4 | GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Sol、GPT-6 Astra |
| [SevnX](https://www.hvoyai.com/relaySite?id=40174&name=SevnX&source=monthly_report&position=external_entry) | 4 | 同上 |
| [Euzhi](https://www.hvoyai.com/relaySite?id=40048&name=Euzhi&source=monthly_report&position=external_entry) | 4 | 同上 |

Gemini 4 Carbon / Neon 上线时间太短，样本还不够，这次先不列；DeepSeek V4.1 Flash 和 GPT Image 2 下个月补上。

> 名单只反映 11 月的表现，不代表永久担保。中转站的价格和稳定性随时可能变，充钱前以实时数据为准，大额充值前一定自己先测一遍。

---

## 怎么选最省心（11 月版）

1. **写代码求稳**：选 Claude Opus 5.5 或 Fable 5.2。模型本身靠谱，但站和站差距太大，直接从上面名单里挑，最好备两个站防抽风。
2. **追新讲性价比**：直接上 GPT-6.2 Sol / Astra，比上一代便宜，而且几乎没假货。
3. **跑大批量、抠成本**：DeepSeek V4.1 Flash，这个月又降了 22%，闭眼冲。
4. **还想用老一代 GPT（6.1 Sol、6 Astra）**：虽然在降价，但自测有四分之一不通过，务必先测再充。
5. **新模型刚出的第一周**：小额试水就行，千万别一把梭哈。

---

## 口径说明

* **范围**：只统计关注度高的主流模型。
* **价格**：抓取各站公开价格页，统一折算成人民币 / 百万 tokens，先算单渠道周内日价，再取全站中位数。按次、按秒计费的模型（比如视频模型）不计入。
* **上架速度**：以站点公开价格页首次出现该模型的日期为准，发布当天算第 0 天。
* **通过率**：只算成功返回的请求。“收录站”来自 hvoyai.com 持续监测，“用户自测”来自用户在站内的免费检测（已去重）。
* **可用率**：持续监测中成功拿到回复的请求占比。
* **关注度**：只统计各模型榜单的跳转点击，已剔除异常刷量。
* **靠谱名单**：按第七节规则自动跑出，不接受任何形式的付费上榜。
* 所有数据仅代表 11 月观测结果，实时行情请直接看 hvoyai.com。

*想知道你手里的 API 是不是真货？来 hvoyai.com，免费测一下。*