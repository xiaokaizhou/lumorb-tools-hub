# Apify Store 推广文案包 — mr.xiao（15 个 Actor）

> 版本：2026-12-13 · 覆盖 apify.com/mr.xiao/ 下已上架的全部 15 个 Actor
> 用法：每段文案均可直接复制发布。改写时只改措辞与场景，**不要改数字**。
> Store 主页：https://apify.com/mr.xiao/ · 自有落地页（已上线）：https://xiaokaizhou.github.io/lumorb-tools-hub/ · 源码与核价数据：https://github.com/xiaokaizhou/lumorb-tools-hub

---

## 0. 事实基准与写作规则

### 0.1 价格口径（发布前请先读这一条）

Apify Store 每个 Actor 页面有两处价格：**Pricing 组件**（客户实际支付）与 **description / README 正文**（我们自己写的文案）。两者现在一致，但只写最低档会误导读者。

- **本文件所有文案一律以 Pricing 组件为准**：Store 页面显示的 "from $X" = `actors.json` 里 `pricing.apify-default-dataset-item.tiers.GOLD`（15 个 Actor 的当前档位都是 `tier: GOLD`），Free 档客户实付 = 同一对象的 `tiers.FREE`；`perEvent` 只是单价分子，不要直接写进文案。
- 2026-12-13 已核对页面：HN scraper 显示 `from $0.18 / 1,000 hacker news items extracted`（Free 档实付 $0.25）；ATS scraper 显示 `from $0.65 / 1,000 job listings extracted`（Free 档实付 $0.90）；VIES 校验器显示 `from $2.16 / 1,000 vat/iban/invoice verified`（Free 档实付 $3.00）。
- **凡是出现价格的地方都要同时给出两档**：页面展示的是最低档 "from $X"，Free 档客户实际按 $Y 付款（例：ATS 页面 `from $0.65`，Free 档 $0.90；HN 页面 `from $0.18`，Free 档 $0.25；VIES 页面 `from $2.16`，Free 档 $3.00）。统一写成 "from $X …（$Y on the Free plan）"；只写最低档会让 Free 档客户以为按最低价结算。附录 A 是这两档价的对照表。

### 0.2 实价总表（写文案时对照这里）

| # | Actor slug | 页面实价 / 1,000 条（GOLD 档） | Free 档实付 / 1,000 条 | 单价（perEvent） | 计费口径 |
|---|---|---|---|---|---|
| 1 | `remote-jobs-aggregator-remotive-arbeitnow` | **$0.40** / 1,000 jobs | $0.55 | $0.000396 | Pay per event，起步费 $0 |
| 2 | `hacker-news-jobs-posts-comments-scraper` | **$0.18** / 1,000 items | $0.25 | $0.00018 | Pay per event，起步费 $0 |
| 3 | `evm-token-honeypot-dex-liquidity-scanner` | **$0.36** / 1,000 tokens | $0.50 | $0.00036 | Pay per event，起步费 $0 |
| 4 | `domain-dns-spf-dmarc-ssl-security-auditor` | **$0.32** / 1,000 domains | $0.45 | $0.000324 | Pay per event，起步费 $0 |
| 5 | `github-repo-contributors-leads-extractor` | **$0.49** / 1,000 profiles | $0.60 | $0.00049 | Pay per event，起步费 $0 |
| 6 | `sec-edgar-insider-form4-8k-filings-tracker` | **$0.50** / 1,000 filings | $0.70 | $0.000504 | Pay per event，起步费 $0 |
| 7 | `shopify-store-products-prices-scraper` | **$0.32** / 1,000 products | $0.45 | $0.000324 | Pay per event，起步费 $0 |
| 8 | `website-email-phone-social-tech-extractor` | **$0.58** / 1,000 sites | $0.80 | $0.000576 | Pay per event，起步费 $0 |
| 9 | `ats-jobs-scraper-greenhouse-lever-ashby` | **$0.65** / 1,000 listings | $0.90 | $0.000648 | Pay per event，起步费 $0 |
| 10 | `bulk-email-verifier-mx-spf-dmarc` | **$0.35** / 1,000 emails | $0.49 | $0.000353 | Pay per event，起步费 $0 |
| 11 | `eu-vies-vat-iban-invoice-validator` | **$2.16** / 1,000 verifications | $3.00 | $0.00216 | Pay per event，起步费 $0 |
| 12 | `ai-agent-x402-mcp-llms-txt-auditor` | **$3.60** / 1,000 audits | $5.00 | $0.0036 | Pay per event，起步费 $0 |
| 13 | `osv-kev-sbom-supply-chain-auditor` | **$2.88** / 1,000 audits | $4.00 | $0.00288 | Pay per event，起步费 $0 |
| 14 | `sec-edgar-xbrl-financials-ratios` | **$1.99** / 1,000 reports | $2.50 | $0.00199 | Pay per event，起步费 $0 |
| 15 | `iso-20022-xml-payment-validator` | **$2.88** / 1,000 validations | $4.00 | $0.00288 | Pay per event，起步费 $0 |

### 0.3 写作规则（15 个 Actor 通用）

1. **价格**：只用上表实价，写两位小数（$0.40 / $0.18 / $0.32 …），并且**同一处必须带出 Free 档实付价**（例：`from $0.40 per 1,000 jobs, $0.55 on the Free plan`）。
2. **起步费**：可以写 `$0 start fee`；**不能写成 free**——按事件计费仍然收钱。
3. **价格对比**：只用 `verified-price-claims.json` 里已核实的 Apify Store 同类公开价格。允许的写法只有两种：(a) `from $X … $Y on the Free plan …`；(b) `The $X from-price is below the $M median of the N comparable tools in the Apify Store that publish prices.`（仅限 `below_median_gold=true` 且 `pool_n>=3` 的 actor）。domain-dns / evm / eu-vies / hacker-news / shopify / website-email / ai-agent 在同类里价格最低，可以加 `and it is the lowest price among them`，但**禁止**写"最便宜的工具""全网最低"。**禁止**再用 `$1/1K` 作基准（已无依据）、**禁止**点名竞品、**禁止**引用中位数以外的数字、**禁止**任何未经实测的速度/成功率对比。github 的 from 价 $0.49 低于中位价 $0.68（12 家公开价格）→ 可写 "below the $0.68 median"，但同类还有 2 家更便宜，禁止写"最低价"；sec-xbrl 的 from 价 $1.99 低于中位价 $2.00（7 家公开价格）→ 可写 "below the $2.00 median"，但 Free 档 $2.50 高于中位价 → 只讲 from 价，不提 Free 档；iso-20022 在 Store 里找不到同类工具 → 不做任何价格对比。
4. **不写规模**：目前每个 Actor 的真实数据是 1 个总用户、0 条评论、0 收藏、评分 0.0。禁止出现 "trusted by thousands"、"most popular"、"highly rated"、客户 logo。
5. **只写真实字段**：字段名必须来自该 Actor 的实际输出，不要给字段起通用名。
6. **只写真实来源**：例如 "official Algolia HN API"、"Greenhouse/Lever/Ashby career APIs"、"European Commission VIES API"、"OSV.dev + CISA KEV"、"GoPlus + DexScreener"、"Cloudflare DoH"。不得暗示与这些机构存在合作或背书。
7. **中英比例**：正文英文为主；中文只出现在本文件的结构说明与括注里。
8. **去重**：同一个 Actor 在不同 subreddit / 群里，**首句必须改写**，正文结构可以变，但不要整段复制（被判 spam 的主要死因）。
9. **subreddit 规则**：投放前逐个确认目标 subreddit 的 self-promotion 政策，文末已标出建议投放的 subreddit，仅作起点。

### 0.4 版式约定

每个 Actor 一节，固定六个投放位：`X / Twitter 短贴`（≤240 字符，含链接）、`Reddit`、`Hacker News Show HN`、`LinkedIn`、`Discord / 社区群`、`Email / 私信外联`。
每节开头是「事实卡」，发布前对着它核数字。X 短贴的字符数已用脚本逐条校验（见附录 C）。

---

## 1. 每个 Actor 的核心卖点一句话

| # | slug | 一句话价值主张（含具体数字） | 最适合的受众关键词 |
|---|---|---|---|
| 1 | `remote-jobs-aggregator-remotive-arbeitnow` | 三个远程职位 API（Remotive / Arbeitnow / Jobicy）合成一份带薪资、标签和投递链接的干净数据集——**$0.40 / 1,000 jobs**（Free 档 $0.55），低于同类中位价 $2.00（13 家公开价格），无浏览器 | remote jobs API, job feed aggregator, remote tech jobs, recruiting pipeline, job board data |
| 2 | `hacker-news-jobs-posts-comments-scraper` | Hacker News 首页 / Show HN / Ask HN 的 story 行，加上把「Who Is Hiring?」评论解析成 **4 个字段**（titleOrCompany / isRemote / applyOrTargetUrl / contactEmail）的 comment 行——**$0.18 / 1,000 items**（Free 档 $0.25），低于同类中位价 $1.34（20 家公开价格），且是同类最低价 | HN scraper, Show HN, who is hiring, tech job leads, HN API, Algolia |
| 3 | `evm-token-honeypot-dex-liquidity-scanner` | 一次运行对你指定的合约同时给出 GoPlus 的 **6 项**风险信号（honeypot / 源码未验证 / 买税 / 卖税 / 可增发 / 代理合约）与 DexScreener 的行情信号（价格 / 流动性 / 24h 量 / 持币地址数），覆盖 **5 条链**——**$0.36 / 1,000 tokens**（Free 档 $0.50），低于同类中位价 $5.50（4 家公开价格），且是同类最低价 | honeypot detector, token security, DEX liquidity, rug check, Base/BSC/Polygon, token screener |
| 4 | `domain-dns-spf-dmarc-ssl-security-auditor` | 每个域名一次查 **5 类 DNS 记录**（NS / MX / SPF / DMARC / CAA，经 Cloudflare DoH）+ **3 项 HTTP 侧信号**（HTTPS 可达、HSTS、CSP），评分由 7 项信号合成（X-Frame-Options 只参与评分、不单独返回字段），并给出 0–100 安全等级——**$0.32 / 1,000 domains**（Free 档 $0.45），低于同类中位价 $1.30（6 家公开价格），且是同类最低价 | SPF DMARC audit, email deliverability, domain security grade, cold email, MSP lead gen |
| 5 | `github-repo-contributors-leads-extractor` | 把指定公开仓库的贡献者变成 **13 个字段**的开发者线索（用户名 / 真名 / 公司 / 地区 / 公开邮箱 / X 账号 / 主页链接 / 粉丝数 / 博客地址 / bio / contributions / publicRepos / 仓库名）——**$0.49 / 1,000 profiles**（Free 档 $0.60），from 价 $0.49 低于同类中位价 $0.68（12 家公开价格） | GitHub lead gen, developer leads, contributor scraper, dev outreach, open source prospecting |
| 6 | `sec-edgar-insider-form4-8k-filings-tracker` | 官方 SEC EDGAR 实时源，**4 类申报文件**（Form 4 内幕交易 / 8-K 重大事件 / 10-K / 10-Q）按 ticker 拉取并附原始文件 URL——**$0.50 / 1,000 filings**（Free 档 $0.70），低于同类中位价 $2.00（7 家公开价格） | SEC EDGAR, Form 4 insider trading, 8-K, filing tracker, stock screener, US public companies |
| 7 | `shopify-store-products-prices-scraper` | 纯 HTTP 读 Shopify 公开 JSON 目录：每个商品一行 + `variants[]`（id / title / sku / price / compareAtPrice / available），折扣与库存直接给字段——**$0.32 / 1,000 products**（Free 档 $0.45），低于同类中位价 $1.80（17 家公开价格），且是同类最低价，零浏览器 | Shopify scraper, price monitoring, product catalog, ecommerce data, competitor pricing |
| 8 | `website-email-phone-social-tech-extractor` | 每个站点抓首页 + 同域的 contact / about / imprint / privacy 等子页（默认 3 个，最多 6 个），产出邮箱、电话、**6 个社媒链接**与 **24 项**技术栈特征——**$0.58 / 1,000 sites**（Free 档 $0.80），低于同类中位价 $3.50（15 家公开价格），且是同类最低价 | email finder, contact scraping, tech stack detection, B2B enrichment, LinkedIn prospecting |
| 9 | `ats-jobs-scraper-greenhouse-lever-ashby` | 直接读 Greenhouse / Lever / Ashby 三个 ATS 公开接口拿在职雇主的真实岗位，支持关键词 / 远程过滤（location 只是输出字段）——**$0.65 / 1,000 listings**（Free 档 $0.90），低于同类中位价 $1.43（18 家公开价格），零浏览器 | ATS scraper, Greenhouse, Lever, Ashby, job board data, recruiting pipeline |
| 10 | `bulk-email-verifier-mx-spf-dmarc` | 发信前先验：RFC 语法、**34 个一次性/ burner 域名**、**22 个角色邮箱前缀**、实时 MX/SPF/DMARC、邮件服务商，外加 0–100 可投递评分——**$0.35 / 1,000 emails**（Free 档 $0.49），低于同类中位价 $0.70（19 家公开价格） | email verifier, MX check, disposable email, bounce prevention, cold outreach deliverability |
| 11 | `eu-vies-vat-iban-invoice-validator` | 一次运行做 **3 项**欧盟合规检查：VIES 官方接口验 VAT、IBAN Mod-97、发票 VAT 与行项金额的精确小数核对——**$2.16 / 1,000 verifications**（Free 档 $3.00），低于同类中位价 $4.00（3 家公开价格），且是同类最低价 | VIES VAT check, IBAN validation, invoice audit, EU compliance, AP/AR automation |
| 12 | `ai-agent-x402-mcp-llms-txt-auditor` | 一次审计覆盖 **14 个 AI 爬虫**（GPTBot / ClaudeBot / PerplexityBot…）+ `/llms.txt` 质量 + `/.well-known/x402` + OpenAPI 可发现性，共 **17 项检查**——**$3.60 / 1,000 audits**（Free 档 $5.00），低于同类中位价 $50.00（7 家公开价格），且是同类最低价 | AI crawler audit, llms.txt, x402, AI search readiness, GEO, agent discoverability |
| 13 | `osv-kev-sbom-supply-chain-auditor` | npm / PyPI / Go / crates.io **4 个生态**的依赖对活体 OSV 公告与 CISA KEV 交叉核查，再标出仿冒包名与恶意安装脚本钩子（计费单位是**每次审计结果**，不是按包计费）——**$2.88 / 1,000 audits**（Free 档 $4.00），低于同类中位价 $6.00（7 家公开价格） | SBOM, OSV, CISA KEV, typosquat, supply chain security, CI pipeline |
| 14 | `sec-edgar-xbrl-financials-ratios` | 从官方 XBRL 10-K/10-Q 事实里抽出 **6 项**财务值（revenue / netIncome / cashAndEquivalents / totalAssets / totalLiabilities / operatingCashFlow，每项带 `.valueUsd`）加 3 个 `computedRatios`——**$1.99 / 1,000 reports**（Free 档 $2.50），价格覆盖 6 项财务值 + 3 个 computed ratios + `sourceUrl` 源文件链接（from 价 $1.99 低于同类中位价 $2.00；Free 档 $2.50 高于中位价 → 只讲 from 价） | XBRL financials, company fundamentals, SEC data, financial ratios, ticker lookup |
| 15 | `iso-20022-xml-payment-validator` | 校验 **3 种** ISO 20022 报文（pain.001 / camt.053 / pacs.008），含精确小数 CtrlSum 对账、NbOfTxs 计数、IBAN Mod-97 与 SWIFT BIC——**$2.88 / 1,000 validations**（Free 档 $4.00），Store 内没有同类工具可对比，不做价格对比 | ISO 20022, pain.001, camt.053, pacs.008, IBAN, payment validation, treasury |

> 读表提示：价格对比只按 §0.3 规则 (b) 的口径写——括号里的中位价与家数来自 `verified-price-claims.json`；**#14 sec-xbrl 的 from 价高于同类中位价 $2.00**，只讲「一次运行覆盖 6 项财务值 + 3 个 computed ratios + 源文件链接」；**#15 iso-20022 在 Store 里没有同类工具**，一律不做价格对比。

---

## 2. 各 Actor 文案（按发布顺序编号 1–15）

### 2.1 `remote-jobs-aggregator-remotive-arbeitnow` — Remote Jobs Aggregator (Remotive, Arbeitnow & Jobicy)

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow |
| 实价 | **$0.40 / 1,000 jobs**（Free 档实付 $0.55；起步费 $0，按事件计费） |
| 数据来源 | Remotive、Arbeitnow、Jobicy 三个公开职位 API |
| 输出字段 | source（remotive / arbeitnow / jobicy）、jobId、company、title、location、salary（来源没给时留空）、category、tags[]、applyUrl、publishedAt |
| 输入能力 | keyword 过滤（匹配 title / company / tags）、maxJobs（1–2,000，默认 50，跨三个来源合计） |
| 技术特征 | 调用来源方公开的 JSON API（非抓网页）；无浏览器、无代理 |

**X / Twitter 短贴（≤240 字符）**

Remotive + Arbeitnow + Jobicy in one remote-jobs dataset — salary, tags and apply URLs. from $0.40 per 1,000 jobs ($0.55 on the Free plan), $0 start fee, no browser. https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow

**Reddit（建议投放：r/forhire、r/jobs、r/remotejs、r/RemoteWork、r/hiring）**

- 标题：`Merged remote-job feed from Remotive, Arbeitnow and Jobicy — from $0.40 per 1,000 postings ($0.55 on the Free plan)`
- 正文：
  > Three of the main remote-job boards still publish separate public APIs, so you either run three parsers or miss two thirds of the market. This actor calls all three and hands you one row per opening.
  >
  > What comes back: source, jobId, title, company, location, salary when the source publishes it, category, tags, publish date and a direct apply URL. There is a keyword filter if you only want, say, AI or design roles.
  >
  > Price is pay-per-event — from $0.40 per 1,000 jobs, $0.55 on the Free plan, $0 start fee, no monthly plan. The $0.40 from-price is below the $2.00 median of the 13 comparable tools in the Apify Store that publish prices. No headless browser is involved because there is no HTML to scrape, so runs are fast and the field names stay the same between runs.
  >
  > Store: https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow

**Hacker News Show HN**

- 一句话：`Show HN: One remote-jobs dataset from Remotive, Arbeitnow and Jobicy — from $0.40 per 1,000 jobs ($0.55 on the Free plan), no browser`
- 说明第一段（技术实现）：
  > It calls the three public JSON APIs directly (Remotive, Arbeitnow, Jobicy), maps every record onto one schema — source, jobId, title, company, location, salary where published, category, tags, publish date, apply URL — and then applies an optional keyword filter. There is no HTML parsing and no headless browser in the loop, so the output schema is identical on every run and a failed request is a retry, not a parsing bug.
- 说明第二段（价格）：
  > Pricing is pay-per-event from $0.40 per 1,000 jobs, $0.55 on the Free plan, with a $0 start fee: a 10,000-job backfill is $4 at the standard rate, and a 500-row trial costs $0.20. The field layout matters as much as the price — salary and the apply URL are separate columns instead of a blob of description text, so you can filter or dedupe on them directly. Store: https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow

**LinkedIn（面向企业数据采购 / 招聘运营）**

> Most teams that need a remote-jobs feed end up maintaining three parsers, because the three main boards still publish separate public APIs. We packaged them into one actor that returns one normalized row per opening — source, jobId, title, company, location, salary where published, category, tags and a direct apply URL — so a recruiting-ops or data-procurement team can plug a single feed into their pipeline instead of reconciling three schemas. It runs pay-per-event from $0.40 per 1,000 jobs, $0.55 on the Free plan, with a $0 start fee and no browser runtime — a 2,000-row pilot run is $0.80 at the standard rate. Employer-side openings from Greenhouse, Lever and Ashby are available as a separate actor on the same profile. https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow

**Discord / 社区群分享版**

> Quick one for anyone pulling remote jobs: Remotive, Arbeitnow and Jobicy all have public APIs, so this actor just calls all three and gives you one clean dataset — source, jobId, title, company, location, salary, category, tags and an apply link. from $0.40 per 1,000 jobs ($0.55 on the Free plan), $0 start fee, and no headless browser because there's nothing to scrape. Keyword filter included, so you can pull just AI or design roles. If that saves you a weekend of gluing three JSON feeds together: https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`One remote-jobs feed, three sources`（35 字符）
- 正文：
  > Hi — we published an actor that merges Remotive, Arbeitnow and Jobicy into a single dataset with salary and apply links, from $0.40 per 1,000 jobs, $0.55 on the Free plan, with a $0 start fee. If you already pay per event for a remote-jobs feed, a 500-row side-by-side costs $0.20 at the standard rate and you can diff the fields before switching: https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow

---

### 2.2 `hacker-news-jobs-posts-comments-scraper` — Hacker News Posts, Who Is Hiring Jobs & Comments

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper |
| 实价 | **$0.18 / 1,000 items**（Free 档实付 $0.25；起步费 $0，按事件计费） |
| 数据来源 | Hacker News 官方 Algolia API |
| 五种模式 | `who_is_hiring`（默认）、`front_page`、`show_hn`、`ask_hn`、`keyword_search` |
| 两种输出形态 | **story 行**（front_page / show_hn / ask_hn / keyword_search，每条帖子一行）；**comment 行**（who_is_hiring 模式下把月度线程里的每条评论解析成一行职位线索） |
| 「Who Is Hiring?」解析 | `titleOrCompany`、`isRemote`、`applyOrTargetUrl`、`contactEmail` 四项字段 |
| 每行共有字段 | `mode`、`itemId`、`author`、`points`、`createdAt`、`text`、`hnUrl`（story 行另有 `numComments`、`threadTitle`） |

**X / Twitter 短贴（≤240 字符）**

Show HN posts, comments and a parsed 'Who Is Hiring?' thread — company, remote flag, contact email, apply URL. from $0.18 per 1,000 items ($0.25 on the Free plan). https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper

**Reddit（建议投放：r/forhire、r/hiring、r/remotejs、r/jobs、r/webdev）**

- 标题：`HN scraper with an actual "Who Is Hiring?" parser (company, remote flag, email, apply URL) — from $0.18/1K ($0.25 on the Free plan)`
- 正文：
  > It runs on the official HN Algolia API, so you get posts and comments without scraping HTML: front page, Show HN, Ask HN or a keyword search.
  >
  > The part worth using is the monthly "Ask HN: Who is hiring?" thread. Its comments come back as their own rows — company name, whether the post says remote, the contact email, and the apply or target URL — so you don't have to regex a comment blob for every reply. Every row in every mode also carries author, points, createdAt, mode, itemId and the HN link, so a row traces back to the exact item.
  >
  > from $0.18 per 1,000 items, $0.25 on the Free plan, $0 start fee, pay per event. The $0.18 from-price is below the $1.34 median of the 20 comparable tools in the Apify Store that publish prices, and it is the lowest price among them, so 50,000 items — a month of front page plus comments — is $9 at the standard rate. Same schema every run because the source is a JSON API, not a page.
  >
  > Store: https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper

**Hacker News Show HN**

- 一句话：`Show HN: Hacker News posts, comments and a parsed "Who is hiring?" job feed — from $0.18 per 1,000 items ($0.25 on the Free plan)`
- 说明第一段（技术实现）：
  > Everything comes from the official Algolia HN API, so the actor queries the index instead of fetching pages: `who_is_hiring` (default), `front_page`, `show_hn`, `ask_hn` or `keyword_search` as the input mode. The output has two shapes — a row per story for the index modes, and a row per comment for the "Ask HN: Who is hiring?" thread, where each comment is split into per-job fields with company name, an `isRemote` flag, a `contactEmail` and an `applyOrTargetUrl`, so the output can be loaded straight into a sheet or a CRM without post-processing.
- 说明第二段（价格）：
  > Pay-per-event pricing from $0.18 per 1,000 items, $0.25 on the Free plan, with a $0 start fee, so 50,000 items — a month of front page plus comments — is $9 at the standard rate. There is no browser and no proxy in the loop, which means the failure mode is a retryable HTTP error rather than a DOM that changed. Store: https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper

**LinkedIn（面向企业数据采购 / 招聘运营）**

> Hacker News is underused as a structured source: the API is public, the schema is stable, and the monthly "Who is hiring?" thread contains company, contact email, remote flag and apply link — but only if someone parses the comments. This actor does that and returns one row per job lead, alongside regular front-page, Show HN and Ask HN extraction. It is pay-per-event from $0.18 per 1,000 items, $0.25 on the Free plan, with a $0 start fee, so a 10,000-item scouting pass costs $1.80 at the standard rate rather than a retainer. Useful for recruiting teams watching early-stage hiring, and for product teams who want a competitor's launch timeline. https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper

**Discord / 社区群分享版**

> Made a thing for anyone who watches HN for job leads: it uses the official HN API (front page, Show HN, Ask HN, keyword search) and additionally parses the monthly "Who is hiring?" thread into rows — company, remote yes/no, contact email, apply URL. from $0.18 per 1,000 items ($0.25 on the Free plan), $0 start fee, no browser involved. Handy for job hunting, recruiter sourcing, or watching which startups start hiring. https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`HN feed + hiring parser`（23 字符）
- 正文：
  > We built an actor on the official Hacker News API that also parses the monthly "Who is hiring?" thread into company, remote flag, contact email and apply URL — from $0.18 per 1,000 items, $0.25 on the Free plan, with a $0 start fee. If you scrape HN yourself, a 1,000-item side-by-side costs $0.18 at the standard rate: https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper

---

### 2.3 `evm-token-honeypot-dex-liquidity-scanner` — EVM Token Honeypot, Tax & DEX Liquidity Scanner

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner |
| 实价 | **$0.36 / 1,000 tokens**（Free 档实付 $0.50；起步费 $0，按事件计费） |
| 风险来源 | GoPlus：honeypot、源码未验证（isOpenSource）、买税、卖税、可增发（isMintable）、代理合约（isProxy） |
| 行情来源 | DexScreener：价格、流动性、24h 成交量、持币地址数、交易对链接 |
| 覆盖链 | Base、Ethereum、Arbitrum、BSC、Polygon（共 5 条） |
| 扫描方式 | **scanner**：输入 EVM 链 ID + 一批合约地址（每次最多 500 个），一个合约一行；不抓链上全部交易，也不扫全链 |

**X / Twitter 短贴（≤240 字符）**

GoPlus honeypot, tax, mintability + DexScreener price, liquidity, 24h volume — 5 chains in one run. from $0.36 per 1,000 tokens ($0.50 on the Free plan). https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner

**Reddit（建议投放：r/CryptoCurrency、r/ethdev、r/DeFi、r/Tokenomics、r/algotrading）**

- 标题：`Batch EVM token screening: honeypot + tax + liquidity from GoPlus and DexScreener — from $0.36/1K ($0.50 on the Free plan)`
- 正文：
  > Point it at a list of contract addresses and it returns one row per token, combining two official sources instead of one:
  >
  > From GoPlus: honeypot flag, buy tax, sell tax, mintability, proxy contract and whether the source code is verified. From DexScreener: price, liquidity, 24h volume, holder count and the deepest pool's link. Chains covered are Base, Ethereum, Arbitrum, BSC and Polygon.
  >
  > from $0.36 per 1,000 tokens, $0.50 on the Free plan, $0 start fee, pay per event. It is a plain API call per contract — no browser, and no block-by-block scraping of on-chain transactions — so screening 5,000 addresses costs $1.80 at the standard rate.
  >
  > Note this is a screening layer, not an audit: use it to triage what deserves a deeper look.
  >
  > Store: https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner

**Hacker News Show HN**

- 一句话：`Show HN: Bulk EVM token screening — GoPlus risk flags plus DexScreener liquidity, from $0.36 per 1,000 tokens ($0.50 on the Free plan)`
- 说明第一段（技术实现）：
  > The actor takes a chain id and a list of contract addresses, then for each token calls GoPlus for the security fields (is honeypot, buy tax, sell tax, is mintable, is proxy, source code verified) and DexScreener for the market fields (price, liquidity, 24h volume, holder count, pool link), and merges both into one row with a verdict of SAFE, CAUTION or HONEYPOT_OR_HIGH_RISK plus a 0-100 risk score. Both are documented public APIs, so there is no browser and nothing to scrape; a failed token is flagged rather than aborting the batch.
- 说明第二段（价格）：
  > Pay-per-event from $0.36 per 1,000 tokens, $0.50 on the Free plan, with a $0 start fee — screening 10,000 addresses is $3.60 at the standard rate. The two-source merge is the point: risk flags alone tell you a token cannot be sold, and liquidity alone tells you nothing about whether you can sell it, so one row answers both. Store: https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner

**LinkedIn（面向企业数据采购 / 安全负责人）**

> Retail users screen one token at a time in a browser tab; treasury, compliance and research teams need the same check across thousands of contract addresses. This actor returns one row per token, merging GoPlus security fields (honeypot, buy/sell tax, mintability, proxy contract, source code verified) with DexScreener market fields (price, liquidity, 24h volume, holder count) across Base, Ethereum, Arbitrum, BSC and Polygon. It calls the documented APIs directly, so no browser runtime is billed, and it is pay-per-event from $0.36 per 1,000 tokens, $0.50 on the Free plan, with a $0 start fee — a 10,000-token screen is $3.60 at the standard rate. Treat it as triage for a deeper review, not a substitute for one. https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner

**Discord / 社区群分享版**

> If you're triaging a batch of token addresses: this actor hits GoPlus (honeypot, buy/sell tax, mintable, proxy, source code verified) and DexScreener (price, liquidity, 24h volume, holders) for each contract and merges them into one row with a verdict and a risk score. Base, ETH, ARB, BSC, Polygon. from $0.36 per 1,000 tokens ($0.50 on the Free plan), $0 start fee, no browser — just API calls. Triage tool, not a substitute for a real audit. https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Token risk + liquidity, from $0.36/1K (Free $0.50)`（50 字符）
- 正文：
  > We published a bulk screener that merges GoPlus risk flags (honeypot, tax, mintability, proxy) with DexScreener price, liquidity and 24h volume across five chains, from $0.36 per 1,000 tokens, $0.50 on the Free plan, with no start fee. A 2,000-token sample costs $0.72 at the standard rate if you want to compare field coverage: https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner

---

### 2.4 `domain-dns-spf-dmarc-ssl-security-auditor` — Bulk Domain DNS, SPF, DMARC & Security Auditor

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor |
| 实价 | **$0.32 / 1,000 domains**（Free 档实付 $0.45；起步费 $0，按事件计费） |
| DNS 记录 | NS、MX、SPF、DMARC、CAA（经 Cloudflare DoH 查询；不查 A 记录） |
| HTTP 头 | HSTS、CSP；X-Frame-Options 只参与评分，不作为返回字段 |
| 评分 | 0–100，等级 A–D（SPF 20、DMARC 最高 25、CAA 10、HTTPS 可达 15、HSTS 10、CSP 10、X-Frame-Options 10） |
| 典型用途 | MSP / 托管服务获客名单、冷邮件可投递性预筛、域名安全体检 |

**X / Twitter 短贴（≤240 字符）**

7 signals per domain — SPF, DMARC policy, CAA, HTTPS, HSTS, CSP, X-Frame-Options — plus a 0-100 grade. from $0.32 per 1,000 domains ($0.45 on the Free plan). https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor

**Reddit（建议投放：r/emailmarketing、r/sysadmin、r/cybersecurity、r/ITCareerQuestions、r/netsec）**

- 标题：`Bulk domain audit: SPF/DMARC/MX/CAA + HSTS/CSP and a 0-100 grade — from $0.32 per 1,000 domains ($0.45 on the Free plan)`
- 正文：
  > Give it a list of domains and it returns, per domain: NS, MX, SPF, DMARC and CAA records, whether HSTS and CSP are set over HTTP, and a 0–100 security grade mapped to A–D.
  >
  > DNS goes through Cloudflare's DNS-over-HTTPS JSON API rather than scraping a registrar page, so no browser is involved and no output depends on how a site renders.
  >
  > DMARC policy is read from the record itself — reject, quarantine or missing — which is the piece that actually decides whether your cold email has a chance. Pricing is from $0.32 per 1,000 domains, $0.45 on the Free plan, $0 start fee, pay per event; auditing 10,000 domains is $3.20 at the standard rate.
  >
  > Two honest limits: it is a configuration check of the records you publish today, not a penetration test, and it does not test whether the mail server accepts mail.
  >
  > Store: https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor

**Hacker News Show HN**

- 一句话：`Show HN: Bulk domain auditor — SPF/DMARC/MX/CAA plus HSTS/CSP and a graded score, from $0.32 per 1,000 domains ($0.45 on the Free plan)`
- 说明第一段（技术实现）：
  > Every check is a direct API call: DNS records are pulled through Cloudflare's DNS-over-HTTPS JSON endpoint (NS, MX, SPF, DMARC, CAA, plus the DMARC policy tag), and HSTS/CSP come from the response headers of a plain HTTPS GET. The grading is computed from those signals — SPF, DMARC policy, CAA, HTTPS reachability, HSTS, CSP and X-Frame-Options, the last one scoring without being returned as its own field — so the 0–100 score and its A–D band are derived, not copied from a site. It is a screener for a list, not a scanner of one host.
- 说明第二段（价格）：
  > Pay-per-event from $0.32 per 1,000 domains, $0.45 on the Free plan, $0 start fee. A 5,000-domain prospect list costs $1.60 at the standard rate, and a 200-domain pilot costs $0.06 — cheap enough to run on a list before you decide which domains to look at. Store: https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor

**LinkedIn（面向企业数据采购 / 安全负责人）**

> Most domain audits are sold as one-off tools you run by hand. This one is built for lists: give it thousands of domains and it returns NS, MX, SPF, DMARC and CAA records, the DMARC policy (reject, quarantine or missing), HSTS and CSP headers, and a 0–100 security grade. DNS is queried through Cloudflare's DNS-over-HTTPS API rather than a registrar page, so there is no browser runtime and no dependence on how a site happens to render. Pricing is pay-per-event from $0.32 per 1,000 domains, $0.45 on the Free plan, with a $0 start fee — 10,000 domains is $3.20 at the standard rate — which makes it usable for MSP prospecting and cold-email pre-qualification at the same time. It is a configuration check, not a penetration test. https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor

**Discord / 社区群分享版**

> Built this because auditing a list of domains by hand is miserable. Feed it domains, get back NS/MX/SPF/DMARC/CAA records, the DMARC policy (reject / quarantine / missing), HSTS and CSP headers, and a 0–100 grade with an A–D band. DNS goes through Cloudflare DoH, so no browser, no scraping, same output every run. from $0.32 per 1,000 domains ($0.45 on the Free plan), $0 start fee. Handy for MSP lead lists and for filtering domains before cold email. https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Domain audit, from $0.32/1K (Free $0.45)`（40 字符）
- 正文：
  > We published a bulk domain auditor — SPF, DMARC policy, MX, CAA, HSTS, CSP and a 0–100 grade per domain — from $0.32 per 1,000 domains, $0.45 on the Free plan, with a $0 start fee. If you sell MSP or cold-email services, a 1,000-domain pilot costs $0.32 at the standard rate: https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor

---

### 2.5 `github-repo-contributors-leads-extractor` — GitHub Repo Contributors & Dev Leads Extractor

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/github-repo-contributors-leads-extractor |
| 实价 | **$0.49 / 1,000 profiles**（Free 档实付 $0.60；起步费 $0，按事件计费） |
| 输入 | 公开仓库列表（`owner/repo`，每次最多 20 个）；每个仓库 enrichment 的贡献者 1–200 人（默认 15） |
| 抽取对象 | 该仓库的主要贡献者（匿名调用，实践中一次约 50 个 profile；`[bot]` 结尾的账号跳过） |
| 输出字段（13） | repo、username、name、company、location、publicEmail、twitterHandle、profileUrl、followers、blogUrl、bio、contributions、publicRepos |
| 数据边界 | 只读公开数据；profile 没公布的字段留空，不做推测——**不覆盖全 GitHub 用户，也不承诺邮箱命中率** |
| 典型用途 | DevTools / 开源周边 B2B 名单、社区型销售外联 |

**X / Twitter 短贴（≤240 字符）**

Repo contributors as dev leads: company, location, public email, X handle, blog, bio, contributions, publicRepos. from $0.49 per 1,000 profiles ($0.60 on the Free plan). https://apify.com/mr.xiao/github-repo-contributors-leads-extractor

**Reddit（建议投放：r/recruiting、r/sales、r/Entrepreneur、r/devops、r/opensource）**

- 标题：`Turned a repo's contributors into enriched dev leads (company, location, X, email) — from $0.49/1K ($0.60 on the Free plan)`
- 正文：
  > Point it at a repository and it returns the main contributors as lead records: repo, username, full name, company, location, public email where the profile publishes one, X/Twitter handle, profile URL, follower count, blog URL, bio, contributions and public repos.
  >
  > The useful part is that a contributor list is also a company list — if you maintain an open-source project, the people who opened the issues and the PRs are exactly the devs who buy dev tooling.
  >
  > from $0.49 per 1,000 profiles, $0.60 on the Free plan, $0 start fee, pay per event. A 5,000-profile list costs $2.45 at the standard rate, which is why this is worth running before you rent a contact database.
  >
  > It reads public profile data only; fields that are not public come back empty rather than guessed, and calls are anonymous, so a large list is better split into several runs.
  >
  > Store: https://apify.com/mr.xiao/github-repo-contributors-leads-extractor

**Hacker News Show HN**

- 一句话：`Show HN: Repo contributors as enriched developer leads — 13 fields, from $0.49 per 1,000 profiles ($0.60 on the Free plan)`
- 说明第一段（技术实现）：
  > For a given repository the actor walks the contributor list and reads each public profile, keeping thirteen fields: repo, username, name, company, location, public email, X/Twitter handle, profile URL, follower count, blog URL, bio, contributions and public repos. Missing data stays empty instead of being inferred, so a downstream filter on company or location does not have to deal with fabricated rows. The calls are anonymous, which keeps them inside GitHub's unauthenticated rate limit.
- 说明第二段（价格）：
  > Pay-per-event from $0.49 per 1,000 profiles, $0.60 on the Free plan, with a $0 start fee — 10,000 profiles is $4.90 at the standard rate, and a 200-profile pilot costs about $0.10. The cost model matters here because the interesting lists are exactly the large ones: a whole ecosystem of contributors is a few dollars, not a seat. Store: https://apify.com/mr.xiao/github-repo-contributors-leads-extractor

**LinkedIn（面向企业数据采购 / 安全负责人）**

> Open-source maintainers already have a customer list they do not think of as one: the people who file issues, review PRs and depend on their tool. This actor turns a repository's contributors into structured lead records — username, name, company, location, public email where published, X handle, profile URL, follower count, blog URL, bio, contributions and public repos — so a DevTools sales or recruiting team can work the same list without renting a contact database. It is pay-per-event from $0.49 per 1,000 profiles, $0.60 on the Free plan, with a $0 start fee, so a 10,000-profile ecosystem list costs $4.90 at the standard rate and a 1,000-profile pilot is $0.49. Only public profile data is read; nothing is inferred. https://apify.com/mr.xiao/github-repo-contributors-leads-extractor

**Discord / 社区群分享版**

> If you maintain an open-source project, your contributors are a dev list you already have. This actor reads a repo's top contributors and returns username, name, company, location, public email, X handle, profile URL, followers, blog URL, bio, contributions and public repos — 13 fields, public data only, no guessing. from $0.49 per 1,000 profiles ($0.60 on the Free plan), $0 start fee. Same shape for a team prospecting devs into a DevTools product. https://apify.com/mr.xiao/github-repo-contributors-leads-extractor

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Dev leads from any repo`（23 字符）
- 正文：
  > We published an actor that turns any public repo's contributors into 13-field developer leads — company, location, blog URL, bio, contributions, public repos — from $0.49 per 1,000 profiles, $0.60 on the Free plan, with no start fee. If you build a DevTools product, a 1,000-profile pilot costs $0.49 at the standard rate: https://apify.com/mr.xiao/github-repo-contributors-leads-extractor

---

### 2.6 `sec-edgar-insider-form4-8k-filings-tracker` — SEC EDGAR Form 4 Insider & 8-K Filings Tracker

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker |
| 实价 | **$0.50 / 1,000 filings**（Free 档实付 $0.70；起步费 $0，按事件计费） |
| 数据来源 | 美国 SEC EDGAR 官方申报接口（实时） |
| 覆盖文件 | Form 4（内幕交易）、8-K（重大事件）、10-K、10-Q |
| 输入 | 美股 ticker（如 AAPL、NVDA、MSFT、TSLA） |
| 输出 | 文件类型、申报日期、关键字段 + SEC 原始文件直链 |

**X / Twitter 短贴（≤240 字符）**

Official SEC EDGAR feed: Form 4 insider trades, 8-K events, 10-K, 10-Q by ticker, with filing URLs. from $0.50 per 1,000 filings ($0.70 on the Free plan). https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker

**Reddit（建议投放：r/investing、r/stocks、r/fintech、r/algotrading、r/FinancialAnalysis）**

- 标题：`Live SEC EDGAR filings by ticker: Form 4, 8-K, 10-K, 10-Q — from $0.50 per 1,000 filings ($0.70 on the Free plan)`
- 正文：
  > This one reads the SEC's own EDGAR feed instead of a scraped aggregator, so every row points back at the primary document.
  >
  > Per ticker you get the recent filing set: Form 4 insider transactions, 8-K material events, 10-K and 10-Q, each with the filing date and a direct link to the SEC document.
  >
  > Pricing is from $0.50 per 1,000 filings, $0.70 on the Free plan, $0 start fee, pay per event. The $0.50 from-price is below the $2.00 median of the 7 comparable tools in the Apify Store that publish prices. Pulling three years of filings for one ticker costs cents.
  >
  > It is a document tracker, not an analysis tool: it tells you what was filed and when, and it does not interpret whether a filing is good or bad news.
  >
  > Store: https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker

**Hacker News Show HN**

- 一句话：`Show HN: Live SEC EDGAR filings by ticker — Form 4, 8-K, 10-K, 10-Q, from $0.50 per 1,000 filings ($0.70 on the Free plan)`
- 说明第一段（技术实现）：
  > It reads EDGAR directly: the submissions feed gives the recent filing list per company, the ticker is mapped to a CIK first, and each entry carries its form type (Form 4, 8-K, 10-K, 10-Q), the filing date and the URL of the original document on sec.gov. No scraping of third-party filing mirrors, so there is no HTML to parse and no risk of a stale summary replacing the source.
- 说明第二段（价格）：
  > Pay-per-event from $0.50 per 1,000 filings, $0.70 on the Free plan, with a $0 start fee, so a single-ticker history is pennies and a broad watchlist over a quarter stays in single dollars. If you also need the numbers behind the filings rather than the documents, the XBRL financials actor on the same profile extracts normalized revenue, cash flow and ratios. Store: https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker

**LinkedIn（面向企业数据采购 / 安全负责人）**

> Equity research, IR monitoring and compliance teams usually pull filings through a vendor. This actor goes to the SEC's EDGAR feed itself: give it a ticker and it returns recent Form 4 insider transactions, 8-K material events, 10-K and 10-Q, each with its filing date and a direct sec.gov document URL — so every record is traceable to the primary source. Pricing is pay-per-event from $0.50 per 1,000 filings, $0.70 on the Free plan, with a $0 start fee, which keeps a multi-ticker watchlist inexpensive to maintain and makes one-off historical pulls trivial. It reports what was filed and when; interpretation and valuation are deliberately out of scope. https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker

**Discord / 社区群分享版**

> Tracking US filings without a paid terminal: this pulls straight from SEC EDGAR by ticker — Form 4 insider trades, 8-K events, 10-K, 10-Q, with the direct sec.gov document link on every row. from $0.50 per 1,000 filings ($0.70 on the Free plan), $0 start fee. It tells you what was filed and when; it does not tell you whether it's good news. https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`SEC filings, from $0.50/1K (Free $0.70)`（39 字符）
- 正文：
  > We published an actor that reads SEC EDGAR directly and returns Form 4, 8-K, 10-K and 10-Q filings by ticker with direct sec.gov URLs, from $0.50 per 1,000 filings, $0.70 on the Free plan, and no start fee. A 2,000-filing sample costs $1.00 at the standard rate: https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker

---

### 2.7 `shopify-store-products-prices-scraper` — Shopify Store Products, Prices & Variants Scraper

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/shopify-store-products-prices-scraper |
| 实价 | **$0.32 / 1,000 products**（Free 档实付 $0.45；起步费 $0，按事件计费） |
| 技术特征 | 纯 HTTP 调用 Shopify 公开 JSON 端点，零浏览器 |
| 覆盖范围 | 任意 Shopify 店铺根 URL 或 collection URL（单次最多 10,000 商品/URL，默认 50） |
| 输出字段 | storeDomain、productId、handle、title、vendor、productType、productUrl、minPrice、maxPrice、maxDiscountPct、inStock、variantCount、primaryImage、tags、publishedAt、updatedAt + `variants[]`（id / title / sku / price / compareAtPrice / available） |
| 可空字段 | `title`、`vendor`、`minPrice` 可能是 null（源站没发布或没有变体时），不要当错误处理 |

**X / Twitter 短贴（≤240 字符）**

Shopify catalog over plain HTTP: product rows + variants[] (id, title, sku, price, compareAtPrice, available). from $0.32 per 1,000 products ($0.45 on the Free plan). https://apify.com/mr.xiao/shopify-store-products-prices-scraper

**Reddit（建议投放：r/shopify、r/ecommerce、r/dropshipping、r/Entrepreneur、r/printondemand）**

- 标题：`Shopify catalog over plain HTTP — variants, compare-at prices, stock, vendor, images. from $0.32/1K ($0.45 on the Free plan)`
- 正文：
  > Shopify exposes its catalog as JSON, so this doesn't need a browser at all. Point it at a store or a collection and you get one row per product: title, SKU, variant price, compare-at price (so the discount is a field, not something you compute later), stock availability per variant, vendor, tags and high-resolution image URLs.
  >
  > Every row also carries a variants[] array with id, title, sku, price, compareAtPrice and available, so variant-level pricing comes out as structured data. Note that title, vendor and minPrice can come back null when the storefront does not publish them.
  >
  > from $0.32 per 1,000 products, $0.45 on the Free plan, $0 start fee, pay per event. Pulling a 20,000-product catalog is $6.40 at the standard rate — cheap enough to keep a competitor's pricing monitored on a schedule.
  >
  > Caveat: it reads the public storefront endpoints, so a product behind a login or a market-gated collection will not appear.
  >
  > Store: https://apify.com/mr.xiao/shopify-store-products-prices-scraper

**Hacker News Show HN**

- 一句话：`Show HN: Shopify product, variant and price extractor over plain HTTP — from $0.32 per 1,000 products ($0.45 on the Free plan)`
- 说明第一段（技术实现）：
  > It uses Shopify's public JSON endpoints (products.json, per-handle product JSON, collection listings) rather than rendering pages, so there is no headless browser, no Cloudflare challenge to solve and no per-product HTML parsing. Prices are taken at variant level — price and compareAtPrice come straight from the source, so discounts are a data field instead of something you reconstruct from two scrapes, and each row keeps a variants[] array with id, title, sku, price, compareAtPrice and available.
- 说明第二段（价格）：
  > Pay-per-event from $0.32 per 1,000 products, $0.45 on the Free plan, with a $0 start fee; 25,000 products is $8 at the standard rate. Because there is no browser, the per-product cost stays low and the same store produces the same schema on every run, which makes scheduled price monitoring straightforward. Store: https://apify.com/mr.xiao/shopify-store-products-prices-scraper

**LinkedIn（面向企业数据采购 / 安全负责人）**

> Price monitoring usually means either a paid API or a browser-based scraper that breaks when the storefront changes. Shopify's catalog is available as JSON, so this actor reads it directly: titles, SKUs, variant prices, compare-at prices, stock availability per variant, vendor, tags and high-resolution images — for a whole store or a single collection. It is pay-per-event from $0.32 per 1,000 products, $0.45 on the Free plan, with a $0 start fee and no browser runtime, so a 20,000-product competitive catalog costs $6.40 at the standard rate and can be re-run on a schedule. It sees the public storefront only, which is a feature when you are watching a competitor's pricing. https://apify.com/mr.xiao/shopify-store-products-prices-scraper

**Discord / 社区群分享版**

> Shopify stores expose their catalog as JSON, so no browser needed. This actor gives you title, SKU, variant price, compare-at price, stock per variant, vendor, tags and hi-res images, plus a variants[] array (id, title, sku, price, compareAtPrice, available) — for a whole store or one collection. from $0.32 per 1,000 products ($0.45 on the Free plan), $0 start fee. Handy for competitor price watching; remember it's the public storefront view only. https://apify.com/mr.xiao/shopify-store-products-prices-scraper

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Shopify catalog, from $0.32/1K (Free $0.45)`（43 字符）
- 正文：
  > We published a Shopify extractor that reads the public JSON endpoints and returns variant prices, compare-at discounts, stock, vendor and images — from $0.32 per 1,000 products, $0.45 on the Free plan, $0 start fee, no browser. A 2,000-product side-by-side costs $0.64 at the standard rate: https://apify.com/mr.xiao/shopify-store-products-prices-scraper

---

### 2.8 `website-email-phone-social-tech-extractor` — Website Email, Phone, Social & Tech Stack Finder

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/website-email-phone-social-tech-extractor |
| 实价 | **$0.58 / 1,000 sites**（Free 档实付 $0.80；起步费 $0，按事件计费） |
| 扫描页面 | 首页 + 同域的 contact / about / imprint / impressum / privacy 等联系与法务页（maxSubpagesPerSite 0–6，默认 3） |
| 输出 | 邮箱（emails / primaryEmail / emailsCount）、电话（phones）、社交主页（LinkedIn / X / GitHub / Instagram / Facebook / YouTube）、24 项技术栈（techStack / techStackSummary）、domain / url / httpStatus / pagesCrawled / pageTitle |
| 技术特征 | 零浏览器；HTML 静态解析 |

**X / Twitter 短贴（≤240 字符）**

Emails, phones, socials (LinkedIn/X/GitHub/Instagram/Facebook/YouTube) and 24 tech-stack fingerprints per domain. from $0.58 per 1,000 sites ($0.80 on the Free plan). https://apify.com/mr.xiao/website-email-phone-social-tech-extractor

**Reddit（建议投放：r/leadgeneration、r/sales、r/coldemail、r/startups、r/B2BSaaS）**

- 标题：`Enrich a domain list: emails, phones, socials, 24 tech-stack fingerprints — from $0.58/1K sites ($0.80 on the Free plan)`
- 正文：
  > Feed it company URLs and it returns per domain: emails, phone numbers, social profiles (LinkedIn, X, GitHub, Instagram, Facebook, YouTube) and 24 detected technologies.
  >
  > It reads the home page plus the same-domain contact, about, imprint and privacy-style pages a site links to, because that is where small companies actually put contact details and the imprint page is where EU companies legally have to put them. The subpage budget is configurable (up to 6, 3 by default).
  >
  > Tech-stack detection is the part that pays off downstream: Shopify, Next.js, Stripe, HubSpot and 24 technologies in total show up as fields, so you can filter a lead list by stack instead of emailing everyone.
  >
  > from $0.58 per 1,000 sites, $0.80 on the Free plan, $0 start fee, pay per event. A 2,000-company list costs $1.16 at the standard rate. Public pages only — nothing is guessed and nothing is brute-forced.
  >
  > Store: https://apify.com/mr.xiao/website-email-phone-social-tech-extractor

**Hacker News Show HN**

- 一句话：`Show HN: Domain-to-contact enrichment — emails, phones, socials and 24 tech fingerprints, from $0.58 per 1,000 sites ($0.80 on the Free plan)`
- 说明第一段（技术实现）：
  > For each domain the actor fetches the home page plus the same-domain contact, about, imprint and privacy-style pages it links to (up to 6 subpages, 3 by default) over plain HTTP, extracts `mailto:` and `tel:` targets, matches outbound links against known social hosts to pick out LinkedIn, X, GitHub, Instagram, Facebook and YouTube profiles, and fingerprints the stack — script sources, meta tags, cookies and headers — into 24 named technologies.
- 说明第二段（价格）：
  > Pay-per-event from $0.58 per 1,000 sites, $0.80 on the Free plan, with a $0 start fee, so a 5,000-company prospect list costs $2.90 at the standard rate and a 100-company pilot costs $0.06. No browser is involved, which keeps both the cost and the runtime predictable for a list job. Store: https://apify.com/mr.xiao/website-email-phone-social-tech-extractor

**LinkedIn（面向企业数据采购 / 安全负责人）**

> Most enrichment vendors charge per contact found, which makes a list audit expensive before you know whether the list is good. This actor is priced per site instead: give it 2,000 company URLs and it returns per domain the emails and phone numbers found on the home page and the same-domain contact, about and imprint-style pages, the social profiles (LinkedIn, X, GitHub, Instagram, Facebook, YouTube) and 24 detected technologies. The stack field is what makes the list usable — you can filter by Shopify, Next.js, Stripe or HubSpot instead of emailing everyone. Pay-per-event from $0.58 per 1,000 sites, $0.80 on the Free plan, with a $0 start fee means the same 2,000 sites cost $1.16 at the standard rate. It reads public pages only; nothing is inferred. https://apify.com/mr.xiao/website-email-phone-social-tech-extractor

**Discord / 社区群分享版**

> Enrichment per site, not per contact found. Give it company URLs, get back emails, phones, LinkedIn/X/GitHub/Instagram/Facebook/YouTube and 24 tech-stack fingerprints (Shopify, Next.js, Stripe, HubSpot…). It reads the home page plus the same-domain contact, about and imprint-style pages — the imprint page is where EU companies have to publish contact details anyway. from $0.58 per 1,000 sites ($0.80 on the Free plan), $0 start fee, no browser, public data only. https://apify.com/mr.xiao/website-email-phone-social-tech-extractor

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Enrichment from $0.58/1K sites (Free $0.80)`（43 字符）
- 正文：
  > We published a site-level enrichment actor — emails, phones, socials and 24 tech-stack fingerprints, priced per site rather than per contact — from $0.58 per 1,000 sites, $0.80 on the Free plan, no start fee. A 1,000-company sample costs $0.58 at the standard rate: https://apify.com/mr.xiao/website-email-phone-social-tech-extractor

---

### 2.9 `ats-jobs-scraper-greenhouse-lever-ashby` — Greenhouse, Lever & Ashby ATS Jobs Scraper

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby |
| 实价 | **$0.65 / 1,000 listings**（Free 档实付 $0.90；起步费 $0，按事件计费） |
| 数据来源 | Greenhouse、Ashby、Lever 三家 ATS 公开的 career 接口 |
| 覆盖对象 | 在职雇主的真实在招岗位（非聚合站） |
| 输入 | greenhouseCompanies / ashbyCompanies / leverCompanies（按公司 slug 选板）、keyword、remoteOnly、maxJobsPerCompany（1–2,000，默认 20） |
| 过滤 | 关键词（对 title / department / location 做大小写不敏感子串匹配）、远程（remoteOnly）；**没有地区/location 输入过滤**，location 只是输出字段 |
| 输出 | ats、company、jobId、title、department、employmentType、location、isRemote、applyUrl、publishedAt |
| 禁止 | 不要再写 "vs $7/1K incumbents"（未核实的对比，见附录 A） |

**X / Twitter 短贴（≤240 字符）**

Greenhouse, Lever and Ashby career APIs read directly — live openings with keyword and remote filters. from $0.65 per 1,000 listings ($0.90 on the Free plan). https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby

**Reddit（建议投放：r/forhire、r/hiring、r/recruiting、r/remotejs、r/jobs）**

- 标题：`Live Greenhouse / Lever / Ashby openings straight from the ATS APIs — from $0.65 per 1,000 ($0.90 on the Free plan)`
- 正文：
  > Job aggregators give you listings that expired three weeks ago. This reads the employer's own ATS instead: Greenhouse, Ashby and Lever career APIs, so every row is a live, direct-employer opening with its apply URL.
  >
  > Boards are selected per company slug, and keyword filters case-insensitively against title, department or location while remoteOnly keeps the roles that are flagged remote. Output includes ats, company, jobId, title, department, employmentType, location, isRemote, applyUrl and publishedAt.
  >
  > from $0.65 per 1,000 listings, $0.90 on the Free plan, $0 start fee, pay per event. The $0.65 from-price is below the $1.43 median of the 18 comparable tools in the Apify Store that publish prices. No browser: these are documented JSON endpoints, so a 5,000-listing run costs $3.25 at the standard rate and the schema doesn't shift between runs.
  >
  > One caveat worth knowing: Greenhouse's public API publishes no employment type, so those rows always read FullTime; Ashby and Lever report the employer's own commitment.
  >
  > Store: https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby

**Hacker News Show HN**

- 一句话：`Show HN: Greenhouse, Lever and Ashby openings read from the ATS APIs — from $0.65 per 1,000 listings ($0.90 on the Free plan)`
- 说明第一段（技术实现）：
  > Each of the three ATS platforms exposes a public JSON endpoint for its job board, so the actor reads those directly and normalizes the three different response shapes into one row per opening: ats, company, jobId, title, department, employmentType, location, isRemote, applyUrl and publishedAt. Boards are chosen by company slug and filtering happens inside the run — keyword matches title, department or location and remoteOnly keeps remote-flagged roles — so a hiring pipeline pulls only the slice it needs instead of downloading everything and filtering in your own code.
- 说明第二段（价格）：
  > Pay-per-event from $0.65 per 1,000 listings, $0.90 on the Free plan, with a $0 start fee; 10,000 live listings is $6.50 at the standard rate and a single-company board costs a fraction of a cent. There is no browser and no proxy in the path, so runs are fast and a rate limit shows up as a retryable error rather than a silent empty page. Store: https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby

**LinkedIn（面向企业数据采购 / 招聘运营）**

> The job-posting data most teams buy is aggregator data, which is frequently stale. This actor reads the source instead: Greenhouse, Ashby and Lever career APIs, returning live openings from the employer's own board — ats, company, jobId, title, department, employmentType, location, isRemote, applyUrl, publishedAt — with keyword and remote filtering applied inside the run. It is pay-per-event from $0.65 per 1,000 listings, $0.90 on the Free plan, with a $0 start fee and no browser runtime, so a 10,000-listing refresh costs $6.50 at the standard rate rather than a monthly retainer, and a pilot on a single company board costs cents. For agencies and recruiting ops that resell search or matching, the output schema is stable across all three ATS. https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby

**Discord / 社区群分享版**

> Tired of job aggregators listing roles that closed a month ago? This reads the employer's own ATS — Greenhouse, Ashby, Lever — via their public JSON endpoints, so every row is a live opening with the real apply link. Filter by keyword or remote in the run. from $0.65 per 1,000 listings ($0.90 on the Free plan), $0 start fee, no browser, no proxies. https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Live ATS openings, from $0.65/1K (Free $0.90)`（45 字符）
- 正文：
  > We published an actor that reads Greenhouse, Lever and Ashby career APIs directly and returns live employer openings with keyword and remote filters, from $0.65 per 1,000 listings, $0.90 on the Free plan, no start fee. A 1,000-listing sample costs $0.65 at the standard rate: https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby

---

### 2.10 `bulk-email-verifier-mx-spf-dmarc` — Bulk Email Verifier & Validator (MX, SPF, DMARC)

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc |
| 实价 | **$0.35 / 1,000 emails**（Free 档实付 $0.49；起步费 $0，按事件计费） |
| 检查项 | RFC 语法、34 个一次性/burner 域名（固定内置列表）、角色邮箱（22 个常见前缀）、实时 DNS MX/SPF/DMARC、邮件服务商（Google Workspace / M365 等）、可选 SMTP RCPT 探测（`enableSmtpProbe`，默认关闭） |
| 输出 | email、status（VALID / RISKY / INVALID / DISPOSABLE）、reason、deliverabilityScore 0–100、hasMx、primaryMx、hasSpf、dmarcPolicy、mailProvider、isDisposable、isRoleAccount、isFreeProvider、suggestedFix |
| 典型用途 | 冷邮件前清洗名单、名单体检 |

**X / Twitter 短贴（≤240 字符）**

RFC syntax, 34 disposable domains, role addresses, live MX/SPF/DMARC, provider + a 0-100 deliverability score. from $0.35 per 1,000 emails ($0.49 on the Free plan). https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc

**Reddit（建议投放：r/emailmarketing、r/coldemail、r/Entrepreneur、r/sales、r/marketing）**

- 标题：`Verify a list before you send: MX/SPF/DMARC, disposable domains, role emails, 0-100 score — from $0.35/1K ($0.49 on the Free plan)`
- 正文：
  > It takes a list of addresses and returns, per address: RFC syntax validity, whether the domain is one of 34 built-in disposable or burner domains, whether it is a role mailbox (info@, support@…), live DNS MX/SPF/DMARC results, which mail provider sits behind it (Google Workspace, Microsoft 365, …) and a deliverability score from 0 to 100.
  >
  > The DNS part is checked live, so a domain without MX records or without an SPF record is flagged as such instead of being guessed from a pattern.
  >
  > from $0.35 per 1,000 emails, $0.49 on the Free plan, $0 start fee, pay per event. The $0.35 from-price is below the $0.70 median of the 19 comparable tools in the Apify Store that publish prices. Cleaning a 20,000-address list costs $7 at the standard rate. You get the rows back with the reason each address failed, which is the part you can act on.
  >
  > Store: https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc

**Hacker News Show HN**

- 一句话：`Show HN: Bulk email verifier — live MX/SPF/DMARC, disposable domains and a 0-100 score, from $0.35 per 1,000 ($0.49 on the Free plan)`
- 说明第一段（技术实现）：
  > Four things happen per address: a syntax check against the RFC address grammar, a lookup of the domain against a fixed built-in list of 34 disposable and burner domains, detection of role mailboxes (22 common prefixes such as info@ and noreply@), and live DNS lookups for MX, SPF and DMARC plus the mail provider behind the domain. Each result is a separate field, and the aggregate 0–100 deliverability score is computed from those fields rather than returned as an opaque number.
- 说明第二段（价格）：
  > Pay-per-event from $0.35 per 1,000 addresses, $0.49 on the Free plan, with a $0 start fee, so verifying 50,000 addresses costs $17.50 at the standard rate and a 500-address pilot costs $0.18. It is a check, not a send: nothing is delivered and no SMTP credentials are involved. Store: https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc

**LinkedIn（面向企业数据采购 / 运营负责人）**

> Bounced addresses quietly damage a sending domain, and most teams only find out after the campaign. This actor verifies a list before you send: RFC syntax, disposable and burner domains from a fixed 34-domain list, role mailboxes, live DNS MX/SPF/DMARC results, the mail provider behind the domain and a 0–100 deliverability score, with the reason for each rejection returned as its own field. Pricing is pay-per-event from $0.35 per 1,000 addresses, $0.49 on the Free plan, with a $0 start fee, so cleaning a 20,000-address list costs $7 at the standard rate and a 500-address pilot costs $0.18. It inspects and scores addresses; it does not send mail and does not guarantee inbox placement. https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc

**Discord / 社区群分享版**

> Run your list through this before your next cold email: per address you get RFC syntax, disposable/burner domain check (34 built-in domains), role-email detection, live MX/SPF/DMARC, mail provider, and a 0–100 deliverability score — plus the reason anything failed. from $0.35 per 1,000 addresses ($0.49 on the Free plan), $0 start fee. It checks and scores; it never sends. https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Verify lists from $0.35/1K (Free $0.49)`（39 字符）
- 正文：
  > We published a bulk email verifier — syntax, 34 disposable domains, role addresses, live MX/SPF/DMARC, provider and a 0–100 score — from $0.35 per 1,000 addresses, $0.49 on the Free plan, no start fee. A 1,000-address sample costs $0.35 at the standard rate: https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc

---

### 2.11 `eu-vies-vat-iban-invoice-validator` — EU VIES VAT, IBAN & Invoice Compliance Check

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator |
| 实价 | **$2.16 / 1,000 verifications**（Free 档实付 $3.00；起步费 $0，按事件计费） |
| 检查 1 | EU VAT 号：经欧盟委员会 VIES 接口实时核验（含名称/地址比对） |
| 检查 2 | IBAN Mod-97 校验 |
| 检查 3 | 发票 VAT 与行项金额的精确小数核对 |
| 定价提示 | from 价 $2.16 低于同类中位价 $4.00（3 家公开价格），可按 §0.3 规则 (b) 写，并可加 "the lowest price among them"；**禁止**写"全网最低"。主卖点仍然是「一次运行覆盖 3 项检查」 |

**X / Twitter 短贴（≤240 字符）**

One run, three EU checks: live VIES VAT validation, IBAN Mod-97, exact-Decimal invoice VAT/line math. from $2.16 per 1,000 verifications ($3.00 on the Free plan). https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator

**Reddit（建议投放：r/fintech、r/Accounting、r/bookkeeping、r/business、r/Freight）**

- 标题：`One run, three EU compliance checks — live VIES VAT, IBAN Mod-97, invoice VAT math — from $2.16/1K ($3.00 on the Free plan)`
- 正文：
  > Three checks in one actor:
  >
  > 1. VAT numbers are verified live against the European Commission's VIES API — including whether the registered name and address match the counterparty you have on file.
  > 2. IBANs are checked with the ISO 13616 Mod-97 algorithm.
  > 3. Invoice arithmetic is reconciled with exact decimals — VAT rate, per-line totals and the invoice total must agree.
  >
  > from $2.16 per 1,000 verifications, $3.00 on the Free plan, $0 start fee, pay per event. The $2.16 from-price is below the $4.00 median of the 3 comparable tools in the Apify Store that publish prices, and it is the lowest price among them. Each row states which check passed, failed or was skipped, so an AP or AR team can work the exceptions instead of re-reading every invoice.
  >
  > It is a check on the data you provide — it cannot tell you whether a supplier is the right counterparty beyond what VIES reports.
  >
  > Store: https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator

**Hacker News Show HN**

- 一句话：`Show HN: EU compliance in one run — live VIES VAT check, IBAN Mod-97 and invoice arithmetic, from $2.16 per 1,000 ($3.00 on the Free plan)`
- 说明第一段（技术实现）：
  > The VAT check queries the European Commission's VIES service directly and returns its own answer plus the registered name and address, so the caller can compare them against the counterparty rather than just learning "valid". The IBAN check implements ISO 13616 Mod-97 with the standard country length table, and the invoice check uses exact decimal arithmetic — no floating point — to reconcile the VAT rate, each line total and the invoice total.
- 说明第二段（价格）：
  > Pay-per-event from $2.16 per 1,000 verifications, $3.00 on the Free plan, with a $0 start fee: one invoice is a fraction of a cent, 1,000 checks is $2.16 at the standard rate. The reason it is priced per check rather than per document is that all three checks are useful independently — some teams only need the VIES lookup on a supplier list and nothing else. Store: https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator

**LinkedIn（面向企业数据采购 / 财务与采购负责人）**

> EU compliance work is usually split across three tools and three spreadsheets: a VAT lookup, an IBAN validator, and a person reading invoice arithmetic. This actor does all three in one run — VAT numbers verified live against the European Commission's VIES API including the registered name and address, IBANs validated with ISO 13616 Mod-97, and invoice VAT and line totals reconciled with exact decimal arithmetic — reporting each check as passed, failed or skipped so only exceptions need review. Pricing is pay-per-event from $2.16 per 1,000 verifications, $3.00 on the Free plan, with a $0 start fee, which keeps a recurring supplier re-check inexpensive and a single invoice negligible. It validates what you supply; it does not assess counterparty risk. https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator

**Discord / 社区群分享版**

> AP/AR people: one actor, three checks — VAT number verified live against the EU Commission's VIES API (plus registered name/address so you can compare), IBAN Mod-97, and invoice VAT/line math done with exact decimals. from $2.16 per 1,000 checks ($3.00 on the Free plan), $0 start fee. Each row says which check passed, failed or was skipped, so you only touch the exceptions. https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`EU VAT + IBAN in one run`（24 字符）
- 正文：
  > We published an actor that verifies EU VAT numbers live via the European Commission VIES API, checks IBANs with Mod-97 and reconciles invoice VAT and line totals — from $2.16 per 1,000 verifications, $3.00 on the Free plan, $0 start fee. A 200-check sample costs $0.43 at the standard rate: https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator

---

### 2.12 `ai-agent-x402-mcp-llms-txt-auditor` — AI Crawler, llms.txt & x402 Readiness Audit

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor |
| 实价 | **$3.60 / 1,000 audits**（Free 档实付 $5.00；起步费 $0，按事件计费） |
| 覆盖爬虫 | 14 个 AI 搜索爬虫（GPTBot、OAI-SearchBot、ChatGPT-User、ClaudeBot、Claude-Web、PerplexityBot、Google-Extended、Applebot-Extended、CCBot、Bytespider、Amazonbot、Meta-ExternalAgent、DuckAssistBot、Cohere-ai） |
| 其他检查 | `/llms.txt` 质量（`hasValidLlmsTxt`）、`/.well-known/x402` agent 支付清单（`hasValidX402Manifest`）、OpenAPI 支付规范可发现性（`hasOpenApiPaymentSpec`） |
| 输出字段 | `botVerdicts`（每个爬虫一条 BLOCKED / EXPLICITLY_ALLOWED / ALLOWED_BY_DEFAULT / ALLOWED_NO_ROBOTS_TXT）、`aiBotsAllowed`（未被拦截的数量，形如 "14/14"）、`hasValidLlmsTxt`、`hasValidX402Manifest`、`hasOpenApiPaymentSpec`、`agentReadinessScore`（0–100）、`grade`（A–D）、`recommendations`（点名要发布的文件） |
| 请求量 | 每个域名只抓一次 robots.txt，规则按爬虫逐条判定——一次审计 4 个 HTTP 请求，不会为 14 个爬虫各发一次请求 |
| 输入 | 批量网站或 API 域名 |
| 定价提示 | from 价 $3.60 低于同类中位价 $50.00（7 家公开价格），可按 §0.3 规则 (b) 写，并可加 "the lowest price among them"；**禁止**写"全网最低"。主卖点是「一次运行覆盖 17 项检查」 |

**X / Twitter 短贴（≤240 字符）**

Can AI agents reach your site? 14 crawler verdicts, /llms.txt, /.well-known/x402, OpenAPI — 17 checks per audit. from $3.60 per 1,000 ($5.00 on the Free plan). https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor

**Reddit（建议投放：r/SEO、r/LocalLLaMA、r/devops、r/AI_Agents、r/webdev）**

- 标题：`Audit whether AI agents can reach you: 14 crawlers, /llms.txt, x402, OpenAPI — from $3.60/1K ($5.00 on the Free plan)`
- 正文：
  > It runs a batch of websites or API domains and reports, per domain:
  >
  > — how each of 14 AI crawlers (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot and the rest) is treated: allowed in robots.txt, blocked, or not mentioned. robots.txt is fetched once per domain and its rules are evaluated per crawler, so one audit costs four HTTP requests instead of fourteen.
  > — the state of `/llms.txt`: `hasValidLlmsTxt` is true only when the file is served, is longer than 40 characters and is not an HTML fallback page.
  > — whether `/.well-known/x402` is published as a valid manifest (`hasValidX402Manifest`), i.e. whether an agent can pay your endpoint.
  > — whether an OpenAPI payment spec is discoverable (`hasOpenApiPaymentSpec`).
  >
  > Every row also carries `aiBotsAllowed` as a ratio such as 14/14, one `botVerdicts` entry per crawler, an `agentReadinessScore` from 0 to 100, a grade and recommendations naming the exact files to publish.
  >
  > from $3.60 per 1,000 audits, $5.00 on the Free plan, $0 start fee, pay per event, so auditing your 100 competitors costs $0.36 at the standard rate. The $3.60 from-price is below the $50.00 median of the 7 comparable tools in the Apify Store that publish prices, and it is the lowest price among them. Seventeen checks per run beat paying for fourteen single-purpose tools.
  >
  > Store: https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor

**Hacker News Show HN**

- 一句话：`Show HN: Is your site reachable by AI agents? 14 crawler checks, llms.txt, x402 and OpenAPI — from $3.60 per 1,000 audits ($5.00 on the Free plan)`
- 说明第一段（技术实现）：
  > For each domain the auditor fetches robots.txt once and evaluates its rules against the user-agent strings of 14 AI crawlers — GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot and others — reporting one verdict per crawler (BLOCKED, EXPLICITLY_ALLOWED, ALLOWED_BY_DEFAULT, ALLOWED_NO_ROBOTS_TXT) and the count of crawlers that are not blocked in `aiBotsAllowed`, as a ratio such as 14/14. One audit therefore costs four HTTP requests per domain, not fourteen. On top of that it fetches and structurally validates `/llms.txt` (`hasValidLlmsTxt`), probes `/.well-known/x402` for a valid agent-payment manifest (`hasValidX402Manifest`), and checks whether `/openapi.json` exposes a payment spec (`hasOpenApiPaymentSpec`).
- 说明第二段（价格）：
  > Pay-per-event from $3.60 per 1,000 audits, $5.00 on the Free plan, with a $0 start fee — 100 domains is $0.36 at the standard rate, which is the point: one run replaces fourteen separate checks and lets you compare yourself against a competitor list in the same pass. It measures configuration and the crawler rules your robots.txt sets, not whether an AI engine will cite you. Store: https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor

**LinkedIn（面向企业数据采购 / 市场与技术负责人）**

> AI assistants can only answer about a company if their crawlers can actually reach it, and most teams have never checked. This actor audits a batch of sites or API domains for 14 AI crawlers — GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot and the rest — reading the domain's robots.txt once and judging each crawler against those rules, then checks `/llms.txt` structure, `/.well-known/x402` agent-payment metadata and OpenAPI discoverability. Pay-per-event from $3.60 per 1,000 audits, $5.00 on the Free plan, with a $0 start fee means auditing 100 competitors costs $0.36 at the standard rate, so the gap between you and the market can be measured rather than guessed. It reports configuration and crawler rules; it does not predict citation share. https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor

**Discord / 社区群分享版**

> "Can ChatGPT/Perplexity actually read your site?" — this checks that. 14 AI crawlers (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot…), each judged by the domain's robots.txt rules (fetched once per domain, not once per crawler); plus `/llms.txt` valid or not, `/.well-known/x402` manifest published or not, and OpenAPI payment-spec discoverability. Batch a list of domains, from $3.60 per 1,000 audits ($5.00 on the Free plan), $0 start fee. 100 domains = $0.36. https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`AI crawler reachability audit`（29 字符）
- 正文：
  > We published an audit that checks 14 AI crawlers against the domain's robots.txt rules, plus /llms.txt quality, /.well-known/x402 and OpenAPI readiness — from $3.60 per 1,000 audits, $5.00 on the Free plan, $0 start fee. A 50-domain sample costs $0.18 at the standard rate: https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor

---

### 2.13 `osv-kev-sbom-supply-chain-auditor` — SBOM & Dependency Security Auditor (OSV+KEV)

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor |
| 实价 | **$2.88 / 1,000 audits**（Free 档实付 $4.00；起步费 $0，按事件计费） |
| 计费口径 | 计费单位是**一次审计结果**：一份 manifest 提交后输出一次审计（verdict + riskScore + findings），**不是按包计费**——1,000 个包的 lockfile 仍然只有 1 次审计 |
| 生态 | npm、PyPI、Go、crates.io（共 4 个） |
| 检查 1 | 依赖对活体 OSV.dev CVE 的匹配 |
| 检查 2 | CISA KEV（已知被利用漏洞）交叉核对 |
| 检查 3 | 仿冒包名（typosquat）检测（对照 20 个固定常见包名） |
| 检查 4 | 恶意安装脚本钩子标记（preinstall / install / postinstall / prepare） |
| 适用 | AI 编码 Agent 与 CI 流水线在安装依赖前的预检 |

**X / Twitter 短贴（≤240 字符）**

npm, PyPI, Go and crates.io deps vs live OSV CVEs and CISA KEV, plus typosquat and install-hook flags. from $2.88 per 1,000 audits ($4.00 on the Free plan). https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor

**Reddit（建议投放：r/devops、r/cybersecurity、r/node、r/rust、r/Netsec）**

- 标题：`Audit deps before install: live OSV CVEs, CISA KEV, typosquats, postinstall hooks — from $2.88/1K ($4.00 on the Free plan)`
- 正文：
  > Point it at a dependency list and it checks each one on four axes:
  >
  > 1. Does it match a live CVE in Google's OSV.dev database?
  > 2. Is that CVE in CISA's Known Exploited Vulnerabilities catalog — i.e. actually being exploited in the wild, which is a much stronger reason to block it?
  > 3. Is the package name a typosquat of a popular one?
  > 4. Does it carry a postinstall script with the sort of content that runs on every install?
  >
  > Ecosystems covered: npm, PyPI, Go, crates.io. from $2.88 per 1,000 audits, $4.00 on the Free plan, $0 start fee, pay per event. Billing is per audit result, not per package: one audit is one dependency manifest, so a 1,000-package lockfile is a single audit and a pipeline that audits 1,000 manifests is $2.88 at the standard rate. Each row carries projectName, ecosystem, verdict (BLOCK / CAUTION / SAFE), riskScore, packagesScanned and findingsCount.
  >
  > Built for the pre-install step, which is the only step where the hook has not run yet.
  >
  > Store: https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor

**Hacker News Show HN**

- 一句话：`Show HN: Pre-install dependency audit — OSV CVEs, CISA KEV, typosquats and install hooks, from $2.88 per 1,000 ($4.00 on the Free plan)`
- 说明第一段（技术实现）：
  > The actor takes an ecosystem and a list of package names with versions, then queries OSV.dev's batch endpoint for matching advisories and joins each returned CVE ID against the CISA KEV catalog, because a CVE that is in KEV is one being exploited rather than merely published. On top of that it compares each package name against known popular names for typosquat-style near matches, and inspects install-script metadata for postinstall hooks.
- 说明第二段（价格）：
  > Pay-per-event from $2.88 per 1,000 audits, $4.00 on the Free plan, with a $0 start fee — one audit is one dependency manifest, so a 1,000-package lockfile is a single audit while a pipeline that audits 1,000 manifests is $2.88 at the standard rate. It is designed to sit in front of `npm install` or `pip install` in CI, or to gate what an AI coding agent is allowed to pull in. Store: https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor

**LinkedIn（面向企业数据采购 / 安全负责人）**

> Dependency risk is usually discovered after the install, which is the wrong moment — especially for agents that pull packages on their own. This actor runs a pre-install audit over npm, PyPI, Go and crates.io dependencies: each package is matched against live OSV.dev advisories, the returned CVE IDs are cross-checked against CISA's Known Exploited Vulnerabilities catalog, package names are compared for typosquat near-misses, and install hooks are flagged. Pricing is pay-per-event from $2.88 per 1,000 audits, $4.00 on the Free plan, with a $0 start fee, and billing follows the audit result — one audit is one dependency manifest, so a 1,000-package lockfile is one audit and 1,000 manifests are $2.88 at the standard rate. It is a screening gate in front of installation, not a substitute for a full security review. https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor

**Discord / 社区群分享版**

> Pre-install check for your deps: live OSV.dev CVEs, joined against CISA KEV (the "actually being exploited" list), plus typosquat name matching and install-hook flags. npm, PyPI, Go, crates.io. from $2.88 per 1,000 audits ($4.00 on the Free plan), $0 start fee — billing is per audit result and one audit is one manifest, so a 1,000-package lockfile is a single audit. Put it in front of `npm install` or in the CI step before an agent pulls packages. https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`Pre-install dep audit, from $2.88/1K (Free $4.00)`（49 字符）
- 正文：
  > We published a dependency auditor — live OSV.dev CVEs, CISA KEV cross-check, typosquat matching and install-hook flags for npm, PyPI, Go and crates.io — from $2.88 per 1,000 audits, $4.00 on the Free plan, no start fee. One audit is one manifest, so a 100-manifest batch costs $0.29 at the standard rate: https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor

---

### 2.14 `sec-edgar-xbrl-financials-ratios` — SEC EDGAR XBRL Company Financials & Ratios

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios |
| 实价 | **$1.99 / 1,000 reports**（Free 档实付 $2.50；起步费 $0，按事件计费） |
| 数据来源 | 官方 SEC EDGAR XBRL 事实（10-K / 10-Q） |
| 输入 | ticker 或 CIK |
| 规范化指标（6） | 每项都是嵌套对象，金额在 `.valueUsd`：`revenue.valueUsd` / `netIncome.valueUsd` / `cashAndEquivalents.valueUsd` / `totalAssets.valueUsd` / `totalLiabilities.valueUsd` / `operatingCashFlow.valueUsd` |
| 附加 | `computedRatios.netProfitMarginPct` / `computedRatios.debtToAssetsPct` / `computedRatios.liabilitiesToCashMultiple`；另有 `sourceUrl`（该行对应的 SEC company-facts 源文件 URL） |
| 定价提示 | from 价 $1.99 高于同类中位价 $2.00（7 家公开价格）→ **不讲价格优势**，改讲这一档价格覆盖了什么：6 项规范化财务值 + 3 个 computed ratios + 源文件链接 |

**X / Twitter 短贴（≤240 字符）**

XBRL financials from SEC facts: revenue, net income, cash, assets, liabilities, operating cash flow (.valueUsd) + 3 ratios. from $1.99 per 1,000 reports ($2.50 on the Free plan). https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios

**Reddit（建议投放：r/investing、r/fintech、r/stocks、r/datascience、r/algotrading）**

- 标题：`Company financials straight from XBRL facts — 6 normalized metrics + 3 ratios, from $1.99/1K ($2.50 on the Free plan)`
- 正文：
  > Instead of scraping financial tables, this reads the XBRL facts the SEC itself publishes for each filing and normalizes them: revenue, net income, cash, total assets, total liabilities and operating cash flow, by ticker or CIK, each as an object whose amount sits in `valueUsd`. On top of them it computes `netProfitMarginPct`, `debtToAssetsPct` and `liabilitiesToCashMultiple`, and every row keeps `sourceUrl` — the SEC company-facts document the numbers came from.
  >
  > Because the source is structured XBRL rather than an HTML table, the same metric comes back the same way for every company — the thing that usually breaks when you scrape a 10-K yourself.
  >
  > from $1.99 per 1,000 company reports, $2.50 on the Free plan, $0 start fee, pay per event. A 500-company fundamentals screen is $1.80 at the standard rate.
  >
  > Scope: US public companies that file with the SEC, using their reported US-GAAP tags.
  >
  > Store: https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios

**Hacker News Show HN**

- 一句话：`Show HN: Financials from official XBRL facts — 6 normalized metrics and ratios, from $1.99 per 1,000 reports ($2.50 on the Free plan)`
- 说明第一段（技术实现）：
  > The SEC publishes each filing's numbers as structured XBRL facts, so the actor reads those rather than parsing financial tables out of HTML: a ticker is resolved to a CIK, the company-facts document is fetched, and the relevant US-GAAP tags are mapped onto one fixed schema — revenue, net income, cash, assets, liabilities and operating cash flow — after which the ratios are computed from those six numbers. The mapping is explicit, so a metric is either present with a value and period, or absent and marked as absent.
- 说明第二段（价格）：
  > Pay-per-event from $1.99 per 1,000 company reports, $2.50 on the Free plan, with a $0 start fee — a 500-company fundamentals screen is $1.80 at the standard rate and a single company is a fraction of a cent. That price buys the full row: six normalized values with their periods, three computed ratios and the source document link. If you need the filings themselves rather than the numbers, the EDGAR filings actor on the same profile returns the documents. Store: https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios

**LinkedIn（面向企业数据采购 / 财务负责人）**

> Financial data pipelines tend to break on the tables: a 10-K gets restructured and the scrape fails. This actor reads the XBRL facts the SEC publishes for each filing, resolves a ticker to a CIK, and returns the same six normalized metrics for every company — revenue, net income, cash, total assets, total liabilities and operating cash flow, each with its amount in `valueUsd` — plus three computed ratios (net profit margin, debt to assets, liabilities to cash) and the `sourceUrl` of the filing document behind the row. Because every company comes back on one schema, a 500-company fundamentals screen is a single job. Pricing is pay-per-event from $1.99 per 1,000 reports, $2.50 on the Free plan, with a $0 start fee, so that screen is $1.80 at the standard rate. Scope is US public companies filing with the SEC, using their reported US-GAAP tags. https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios

**Discord / 社区群分享版**

> Financials without scraping financial tables: the SEC publishes XBRL facts per filing, so this actor reads those and normalizes them into revenue, net income, cash, assets, liabilities, operating cash flow (each with its amount in `valueUsd`) plus three computed ratios — by ticker or CIK. Same schema for every company, which is the whole point. from $1.99 per 1,000 company reports ($2.50 on the Free plan), $0 start fee; 500 companies = $1.80 at the standard rate. US filers, US-GAAP tags. https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`XBRL financials, from $1.99/1K (Free $2.50)`（43 字符）
- 正文：
  > We published an actor that reads official SEC XBRL facts and returns 6 normalized metrics (revenue, net income, cash, assets, liabilities, operating cash flow, each amount in `valueUsd`) plus three computed ratios and the source document link, by ticker or CIK — from $1.99 per 1,000 reports, $2.50 on the Free plan, $0 start fee. A 200-company sample is $0.72 at the standard rate: https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios

---

### 2.15 `iso-20022-xml-payment-validator` — ISO 20022 XML Payment & Statement Validator

#### 事实卡（发布前对照）

| 项 | 值 |
|---|---|
| Store | https://apify.com/mr.xiao/iso-20022-xml-payment-validator |
| 实价 | **$2.88 / 1,000 validations**（Free 档实付 $4.00；起步费 $0，按事件计费） |
| 报文类型 | pain.001、camt.053、pacs.008（共 3 种，XML 与 JSON） |
| 检查 | 精确小数 CtrlSum 对账、NbOfTxs 笔数核对、IBAN Mod-97、SWIFT BIC 格式 |
| 特性 | 确定性输出，不猜测；MCP / AI-Agent 可直接调用 |
| 定价提示 | Apify Store 内暂无可对照的同类工具 → **不做价格对比**，只讲 from 价 + Free 档实付价，以及这一档价格覆盖的检查项 |

**X / Twitter 短贴（≤240 字符）**

pain.001, camt.053 and pacs.008 validation with exact-Decimal CtrlSum, NbOfTxs, IBAN Mod-97 and BIC checks. from $2.88 per 1,000 ($4.00 on the Free plan). https://apify.com/mr.xiao/iso-20022-xml-payment-validator

**Reddit（建议投放：r/fintech、r/Payments、r/Accounting、r/business、r/ERP）**

- 标题：`Validate ISO 20022 batches: pain.001 / camt.053 / pacs.008 with CtrlSum, IBAN and BIC checks`
- 正文：
  > It takes an XML or JSON payment batch and validates it:
  >
  > — the batch structure for pain.001 (customer credit transfer), camt.053 (statement) and pacs.008 (direct debit);
  > — CtrlSum reconciliation: the declared control sum has to equal the sum of the transactions, computed with exact decimals so 0.1 + 0.2 problems don't appear;
  > — NbOfTxs, the declared transaction count, against the actual number of entries;
  > — IBAN validity via Mod-97, and SWIFT BIC format checks.
  >
  > from $2.88 per 1,000 validations, $4.00 on the Free plan, $0 start fee, pay per event. Every row states which check failed and why, so a rejected batch can be fixed without hand-reconciling the file.
  >
  > It validates structure and arithmetic. Whether a bank accepts the file is their side.
  >
  > Store: https://apify.com/mr.xiao/iso-20022-xml-payment-validator

**Hacker News Show HN**

- 一句话：`Show HN: ISO 20022 batch validator — pain.001, camt.053, pacs.008 with CtrlSum and IBAN checks, from $2.88 per 1,000 ($4.00 on the Free plan)`
- 说明第一段（技术实现）：
  > The actor parses the XML with a namespace-aware parser and then checks the message against the rules that actually cause rejections: the declared control sum must equal the sum of the transactions, and the declared transaction count must match the number of entries. Both are computed with exact decimal arithmetic, not floating point, because floating point is exactly how a batch that should reconcile ends up half a cent off. IBANs are validated with Mod-97 and SWIFT BICs are checked against the 8-or-11 character format.
- 说明第二段（价格）：
  > Pay-per-event from $2.88 per 1,000 validations, $4.00 on the Free plan, with a $0 start fee — validating 1,000 batches is $2.88 at the standard rate and a single file a fraction of a cent. It is deterministic: each result says which rule failed and why, and it is exposed in a shape an AI agent or MCP client can call directly. Store: https://apify.com/mr.xiao/iso-20022-xml-payment-validator

**LinkedIn（面向企业数据采购 / 财务与资金负责人）**

> ISO 20022 batches get rejected for arithmetic reasons that are painful to find by hand: a control sum that is off by a cent because of floating point, or a transaction count that does not match the entries. This actor validates pain.001, camt.053 and pacs.008 batches in XML or JSON, reconciling CtrlSum with exact decimal arithmetic, checking NbOfTxs against the actual entries, and verifying IBANs with Mod-97 and SWIFT BIC formats — each result naming the rule that failed. Pricing is pay-per-event from $2.88 per 1,000 validations, $4.00 on the Free plan, with a $0 start fee, so re-validating a daily payment run costs cents. It checks structure and arithmetic; acceptance by the receiving bank remains their decision. https://apify.com/mr.xiao/iso-20022-xml-payment-validator

**Discord / 社区群分享版**

> For anyone running ISO 20022 files: this validates pain.001, camt.053 and pacs.008 in XML or JSON — CtrlSum reconciliation done with exact decimals (no float drift), NbOfTxs vs actual entry count, IBAN Mod-97 and SWIFT BIC format. Every failed row names the rule it broke. from $2.88 per 1,000 validations ($4.00 on the Free plan), $0 start fee. Also exposed for MCP / agent calls. https://apify.com/mr.xiao/iso-20022-xml-payment-validator

**Email / 私信外联（给竞品用户或社群主）**

- 主题：`ISO 20022 batch validation`（26 字符）
- 正文：
  > We published a validator for pain.001, camt.053 and pacs.008 batches — exact-decimal CtrlSum, NbOfTxs, IBAN Mod-97 and BIC checks — from $2.88 per 1,000 validations, $4.00 on the Free plan, no start fee. A 50-file sample is $0.14 at the standard rate: https://apify.com/mr.xiao/iso-20022-xml-payment-validator

---

## 3. 发布节奏（前 3 周）

### 3.1 为什么是这三个

| 周 | Actor | 选它的理由 | 主渠道（一条一渠道） |
|---|---|---|---|
| **Week 1** | `ats-jobs-scraper-greenhouse-lever-ashby` | ① 需求面最宽：Greenhouse / Lever / Ashby 是招聘与招聘工具圈子里被主动搜索的三个名字，搜"Greenhouse jobs API"的人正在找这个功能；② 受众与我们现有受众（招聘运营 / 获客 / 独立开发者）重合度最高；③ from 价 $0.65/1K、Free 档实付 $0.90/1K，低于同类中位价 $1.43（18 家公开价格），"价格低于中位价 + 直读官方 ATS 接口 + 零浏览器"这三句都能讲实 | HN Show HN（周一发，主战场）+ Reddit r/forhire、r/hiring、r/recruiting（分两天，各改写首句）+ X 两条 + LinkedIn 一条（招聘运营视角）+ 2 个 Discord 招聘群 |
| **Week 2** | `hacker-news-jobs-posts-comments-scraper` | ① 价格话术最强：from 价 $0.18/1K、Free 档实付 $0.25/1K，低于同类中位价 $1.34（20 家公开价格），且是这个同类池里最低的价；② 受众是纯开发者，正好落在 HN 与 r/forhire 这两个我们最熟的场景里；③「Who Is Hiring?」解析器是一个能一句话说清、能演示、能被追问的差异点，比"又一个小爬虫"更容易被回复 | HN Show HN（周一）为主战场；Reddit r/forhire、r/remotejs、r/jobs；X 两条；Discord 开发者群 2 个；给 5 位 HN/招聘社群主发私信 |
| **Week 3** | `github-repo-contributors-leads-extractor` | ① 与前两个互补，不是同一份数据的第三种说法：前两个是"岗位"，这个是"开发者本人"，获客场景直接可用；② 13 个字段（公司 / 地区 / X / 邮箱 / bio / blogUrl / contributions / publicRepos 等）在 DevTools 与开源周边的外联里立刻能用，转化路径最短；③ from 价 $0.49/1K 低于同类中位价 $0.68（12 家公开价格；同类池里还有 2 家更便宜，所以不写"最低价"） | Reddit r/recruiting、r/sales、r/Entrepreneur、r/devops；LinkedIn 一条（数据采购视角）；X 两条；Discord 2 个群；外联 5 位开源维护者/社群主 |

**周与周之间的连接**：Week 2 的文案里点名 Week 1 的 ATS actor（"need employer-side openings instead? that one reads Greenhouse/Lever/Ashby directly"），Week 3 的文案里点名 Week 1（"maintainers already have a customer list"）。三周形成一条线——**招聘数据 → 招聘渠道 → 招聘名单**，而不是十五个互不相干的链接。

### 3.2 每周固定动作（防止只发一轮就停）

| 频率 | 动作 |
|---|---|
| 每周一 | 1 条 HN Show HN（只发我们自己的产品，不做"求关注"型标题） |
| 每周二、周四 | 各 2 条 Reddit（不同 subreddit，首句重写），发完当天回评论 |
| 每周三、周五 | 各 1 条 X + 1 条 LinkedIn（LinkedIn 一条讲成本与合规，一条讲技术实现） |
| 每周 | 2 个 Discord / Slack 群（先回答群里问题，再贴链接，一次只贴一条） |
| 每周 | 5 封个性化外联（给竞品用户、社区主、开源维护者），主题不重复、每封只提一个 actor |
| 每周五 | 回看各渠道点击与运行数，只调整**渠道与首句**，不动事实与数字 |

### 3.3 第 4–8 周备选顺序（按"需求搜索量 × 受众重合度"排）

| 顺位 | Actor | 理由 | 主渠道 |
|---|---|---|---|
| 4 | `domain-dns-spf-dmarc-ssl-security-auditor` | 冷邮件与 MSP 获客的刚需，域名级输入（一次给整批域名，批量审计）比逐条邮箱校验更好卖 | Reddit r/emailmarketing、r/sysadmin；LinkedIn；Discord 安全群 |
| 5 | `evm-token-honeypot-dex-liquidity-scanner` | 加密研究受众有明确痛点（rug check），且两个数据源合并本身就是卖点 | Reddit r/CryptoCurrency、r/ethdev；X；Discord 交易/研究群 |
| 6 | `bulk-email-verifier-mx-spf-dmarc` | 与第 4 位配套（先筛域名再验邮箱），单价低容易试 | Reddit r/coldemail、r/emailmarketing；外联冷邮件服务商 |
| 7 | `website-email-phone-social-tech-extractor` | 覆盖面最广的一个，适合在前面几个建立信任后再推 | Reddit r/leadgeneration、r/sales；LinkedIn 数据采购 |
| 8 | `shopify-store-products-prices-scraper` | 电商/价格监控是另一类预算（电商运营），与开发者受众部分重叠 | Reddit r/shopify、r/ecommerce；X |
| 9 | `sec-edgar-insider-form4-8k-filings-tracker` | 金融数据需求稳定，但对非金融受众吸引力一般，放后面避免稀释前两周的定位 | Reddit r/investing、r/fintech |
| 10 | `sec-edgar-xbrl-financials-ratios` | 与第 9 位同一批人，可在同一轮里一起讲 | 同上 |
| 11 | `osv-kev-sbom-supply-chain-auditor` | AI 编码 Agent 的供应链风险是上升话题，适合配合 AI 安全话题做 | Reddit r/devops、r/cybersecurity；HN |
| 12 | `ai-agent-x402-mcp-llms-txt-auditor` | 话题新（AI 搜索 / x402），适合在 11 位之后借势 | Reddit r/SEO、r/LocalLLaMA；HN |
| 13 | `iso-20022-xml-payment-validator` | 受众最窄但付费意愿强，留给外联和行业社群 | 行业 Discord、LinkedIn、外联 |
| 14 | `eu-vies-vat-iban-invoice-validator` | 欧洲财务/采购流程长，销售周期长，放在外联序列后段 | LinkedIn、外联 |
| 15 | `remote-jobs-aggregator-remotive-arbeitnow` | 与 Week 2 的 HN actor 面向同一批人，可以作为第 2 周的第二条一起发 | Reddit r/jobs、r/remotejs |

> 注：#13 `iso-20022`（from 价 $2.88）在 Apify Store 内没有同类工具可比 → 不做价格对比，只用行业群、外联、LinkedIn 这类更窄但更准的场合；#14 `eu-vies`（$2.16）低于同类中位价 $4.00（3 家公开价格）但绝对价高，适合放在外联序列后段；#15 `remote-jobs`（$0.40）低于中位价 $2.00（13 家公开价格），价格话术强，可留在通用池。

---

## 4. 禁止动作（发布前对照这条清单）

### 4.1 不得暗示规模

- 禁止出现："trusted by thousands of developers"、"used by 1,000+ teams"、"most popular"、"highly rated"、"battle-tested"、"loved by the community"、"our customers"（带客户 logo 或名字）。
- 当前真实数据：每个 Actor **1 个总用户、0 条评论、0 收藏、评分 0.0**。任何"大家都在用""开发者首选"的说法都是假的。
- 也不要用"popular"、"leading"、"the standard"这类隐含规模的词。

### 4.2 不得承诺结果

- 禁止："will double your reply rate"、"guaranteed inbox placement"、"catches 100% of honeypots"、"zero false positives"、"passes every audit"、"never blocked"、"you will find 10 new customers"。
- 允许的是**可验证的动作与数字**：查了哪几个字段、覆盖哪几个来源、单价多少、起步费多少。
- 每个 Actor 的边界要写清楚（已在各节正文里给出）：域名审计不是渗透测试、邮件校验不发送邮件、token 扫描是分诊不是审计、VIES 只校验你给的数据、ISO 20022 只校验结构与算术。

### 4.3 不得写未验证的对比数字

- 竞品价格只能用**已核对的中位价**（见 `verified-price-claims.json`）：from 价低于中位价时固定写 "The $X from-price is below the $M median of the N comparable tools in the Apify Store that publish prices."；其中 7 个 actor 的 from 价在该同类池里最低，可以再补一句"且是这批同类里最低的价"，但不得写成"最便宜的工具""全网最低"。三个边界：github 的 from 价 $0.49 低于中位价 $0.68 但同类还有 2 家更便宜 → 只写 below median，不写最低价；sec-xbrl 的 from 价 $1.99 低于中位价 $2.00（7 家）→ 可写 below median，Free 档 $2.50 高于中位价 → 只比较 from 价；iso 在 Store 内没有同类工具可比 → 不做价格对比。
- **禁止**点名竞品、禁止列出具体竞品价格、禁止用"$1/1K 基准""便宜 N 倍"这类未核对基准、禁止引用抽样区间外的数字（例如旧 description 里的 `$7/1K incumbents`）、禁止任何速度、成功率、"X times faster"之类未经实测的比较。
- 禁止用"官方"、"唯一"来修饰我们的实现（我们不是 SEC / 欧盟委员会 / Cloudflare / GoPlus / DexScreener / CISA / OSV 的官方产品，只能说数据来自它们的公开接口）。
- 禁止比较我们的 API 与竞品 API 的字段数，除非那份字段清单已按同一口径核对。

### 4.4 其他红线

- 不得把 pay-per-event 说成免费或"free"；必须写清 `$0 start fee`，同时说明按事件计费。
- 不得承诺数据时效、完整性或可用性 SLA。
- 不得引用未跑过的示例输出；贴样例前先跑一次真实 run（每个 Actor 的 example run input 都已存在）。
- 不得在 Reddit / HN 重复投放同一段文字（会被判 spam）；不得在群里连贴多条。
- 不得在标题里放竞品商标做对比（可以在正文里说明支持哪些 ATS / 平台名）。
- 不得修改或隐藏价格来制造对比优惠（价格一律按 §0.2 的实价表）。
- 不得在未获得对方同意时引用第三方公司名（作为客户或使用者）——可以作为"支持其 ATS / 其 API"来描述技术来源。

---

## 附录 A：发布前需要先修的素材问题

1. **价格口径统一为两档：Store 页展示的 from 价 + Free 档实付价**。任何一处提到价格，两档都要出现（§0.2 与各节事实卡统一用这张表）：

| Actor | Store 页展示（from） | Free 档实付 |
|---|---|---|
| `ats-jobs-scraper-greenhouse-lever-ashby` | $0.65 / 1,000 jobs | $0.90 / 1,000 jobs |
| `bulk-email-verifier-mx-spf-dmarc` | $0.35 / 1,000 emails | $0.49 / 1,000 emails |
| `domain-dns-spf-dmarc-ssl-security-auditor` | $0.32 / 1,000 domains | $0.45 / 1,000 domains |
| `evm-token-honeypot-dex-liquidity-scanner` | $0.36 / 1,000 tokens | $0.50 / 1,000 tokens |
| `eu-vies-vat-iban-invoice-validator` | $2.16 / 1,000 verifications | $3.00 / 1,000 verifications |
| `github-repo-contributors-leads-extractor` | $0.49 / 1,000 profiles | $0.60 / 1,000 profiles |
| `hacker-news-jobs-posts-comments-scraper` | $0.18 / 1,000 items | $0.25 / 1,000 items |
| `iso-20022-xml-payment-validator` | $2.88 / 1,000 validations | $4.00 / 1,000 validations |
| `osv-kev-sbom-supply-chain-auditor` | $2.88 / 1,000 audits | $4.00 / 1,000 audits |
| `remote-jobs-aggregator-remotive-arbeitnow` | $0.40 / 1,000 jobs | $0.55 / 1,000 jobs |
| `sec-edgar-insider-form4-8k-filings-tracker` | $0.50 / 1,000 filings | $0.70 / 1,000 filings |
| `sec-edgar-xbrl-financials-ratios` | $1.99 / 1,000 reports | $2.50 / 1,000 reports |
| `shopify-store-products-prices-scraper` | $0.32 / 1,000 products | $0.45 / 1,000 products |
| `website-email-phone-social-tech-extractor` | $0.58 / 1,000 sites | $0.80 / 1,000 sites |
| `ai-agent-x402-mcp-llms-txt-auditor` | $3.60 / 1,000 audits | $5.00 / 1,000 audits |

   计费单位词（jobs / emails / domains / tokens / verifications / profiles / items / validations / audits / reports / filings / products / sites）按各 Actor 的 README 与 Store 页面，不要互换。

2. **description / README 的价格写法已改成两档**：actors.json 里 15 条 description 与 15 份 README 现在都是 "from $X per 1,000 …, $Y on the Free plan, $0 start fee" 的口径；原先完全没写价格的 5 个（`eu-vies` / `ai-agent` / `osv` / `sec-xbrl` / `iso`）也已补上两档。**写新文案时不要退回只写一档的旧写法**——只给最低档价会让读者以为所有人都按最低档付费。

3. **老价与老档位已清干净**：`$7/1K incumbents`、"Diamond 档"一类表述在 actors.json、15 份 README.new.md 与 reddit-posts.json 里都已不存在（2026-12-13 核对）；不要再在任何文案里复现。

4. **README 标题里的价格用 from 价**（例如 HN actor 的 README 标题写的是 `$0.18 per 1,000 items`，Free 档 $0.25 放在正文与价格表里）。README 是 Show HN 和 Reddit 里最常被截图的部分，改价时标题和正文一起改。

5. **建议给每个 Actor 附 3 行真实样例输出**：15 个 Actor 的 `exampleRunInput` 都已存在，跑一次真实 run，把前 3 行贴进 Reddit / HN 的正文，可信度比任何形容词都高，也满足"不引用未跑过的输出"这条。

---

## 附录 B：渠道与受众速查

| Actor | 主受众 | 分享文案 | 定价口径 |
|---|---|---|---|
| remote-jobs-aggregator | 招聘运营 / 独立开发者 / job board 建站者 | Reddit、Discord、X | from $0.40/1K（Free $0.55），低于中位价 $2.00（13 家） |
| hacker-news | 开发者 / 求职者 / 招聘者 | HN、Reddit、Discord | from $0.18/1K（Free $0.25），低于中位价 $1.34（20 家），且是同类池里最低的价 |
| evm-token | 加密研究者 / 安全审计 / 量化 | Reddit、X、Discord | from $0.36/1K（Free $0.50），低于中位价 $5.50（4 家），且是同类池里最低的价 |
| domain-dns-auditor | 冷邮件 / MSP / 安全负责人 | Reddit、LinkedIn、外联 | from $0.32/1K（Free $0.45），低于中位价 $1.30（6 家），且是同类池里最低的价 |
| github-contributors | DevTools 销售 / 招聘 / 社区运营 | Reddit、LinkedIn、外联 | from $0.49/1K（Free $0.60），from 价低于中位价 $0.68（12 家）；同类还有 2 家更便宜，不写最低价 |
| sec-edgar-form4 | 金融研究 / 投资 / 合规 | Reddit、X、LinkedIn | from $0.50/1K（Free $0.70），低于中位价 $2.00（7 家） |
| shopify | 电商运营 / 价格监控 | Reddit、X | from $0.32/1K（Free $0.45），低于中位价 $1.80（17 家），且是同类池里最低的价 |
| website-email-phone-social | 获客 / 销售运营 / 数据采购 | Reddit、LinkedIn、外联 | from $0.58/1K（Free $0.80），低于中位价 $3.50（15 家），且是同类池里最低的价 |
| ats-jobs | 招聘运营 / 招聘工具开发者 | HN、Reddit、LinkedIn | from $0.65/1K（Free $0.90），低于中位价 $1.43（18 家） |
| bulk-email-verifier | 冷邮件 / 营销运营 | Reddit、外联 | from $0.35/1K（Free $0.49），低于中位价 $0.70（19 家） |
| eu-vies-vat-iban | AP/AR / 采购 / 财务合规 | LinkedIn、外联、行业群 | from $2.16/1K（Free $3.00），低于中位价 $4.00（3 家），且是同类池里最低的价；讲覆盖度 |
| ai-agent-x402 | AI 搜索 / AI 工程 / 技术负责人 | HN、Reddit、LinkedIn | from $3.60/1K（Free $5.00），低于中位价 $50.00（7 家），且是同类池里最低的价；讲覆盖度 |
| osv-kev-sbom | DevOps / 安全工程 / AI 编码 Agent 团队 | HN、Reddit、LinkedIn | from $2.88/1K（Free $4.00），低于中位价 $6.00（7 家）；讲覆盖度 |
| sec-edgar-xbrl | 金融数据 / 研究 / 量化 | Reddit、LinkedIn | from $1.99/1K（Free $2.50），低于中位价 $2.00（7 家）→ 可写 below median；Free 档高于中位价，只讲 from 价 |
| iso-20022 | 资金 / 支付 / 银行对接 | 行业群、外联、LinkedIn | from $2.88/1K（Free $4.00），Store 内无同类可比 → 只讲覆盖度 |

---

## 附录 C：发布前 60 秒自查

1. 价格与 §0.2 实价表一致吗？**两档价（from + Free）都写了吗**？起步费写的是 `$0 start fee` 而不是 "free"？
2. 有没有出现"用户数 / 评分 / 客户 logo / most popular"？（有就删）
3. 有没有承诺结果（"保证投递"、"不会漏报"）？（有就改成"检查了哪些字段"）
4. 对比数字是不是只用了 §4.3 里核对过的中位价，没有点名竞品、没有 "$1/1K 基准""便宜 N 倍"、没有 `$7/1K` 这类区间外数字？
5. Reddit 首句与这一周其他 subreddit 是否重复？subreddit 的 self-promotion 规则确认了吗？
6. 贴的样例输出是真实跑出来的吗？
7. 文中的字段名与 Actor 的实际输出一致吗？

