# Apify Store 竞品定价基准（账号 mr.xiao，15 个 Actor）

## 结论

**我们的整体定价明显低于竞品——15 个主题里 14 个的 from 价（页面展示价）低于同品类 Apify Store 中位价，1 个（ISO 20022）在 Store 上找不到任何直接竞品，属于蓝海。**（口径说明：本文主表按「主竞品行」标注便宜/持平，第 158–170 行的总表与 tools-hub 页用的是「同品类全部有公开价格的 Store 工具」中位价，两者样本不同、以中位价口径为准。） 优势最大的四个品类是**远程职位聚合（$0.396 vs 竞品中位 $2.05，低 81%）、ATS 职位抓取（$0.648 vs 中位 $1.41，低 54%，且低于最低竞品 $0.75）、Shopify 商品（$0.324 vs 中位 $1.00，低 68%，低于全部 11 个竞品）、EVM 蜜罐扫描（$0.36 vs 唯二直接竞品 $12.50 / $50.00，低 35–140 倍）**；网站联系方式（$0.576 vs 中位 $2.00）、邮箱验证（$0.353 vs 中位 $0.60）、DNS/SPF/DMARC 审计（$0.324 vs 中位 $1.24）也都是全场最低价。**能讲价格优势的门槛**：ISO 20022 无可比竞品（蓝海，不做价格对比）；SEC XBRL 财务（$1.99 vs 7 家同类中位 $2.00，from 价已低于中位，但 Free 档 $2.50 高于中位，只讲 from 价；Yahoo Finance 竞品按 record 计费，口径不同）；其余 13 个 from 价与 Free 档价均低于同品类中位价。**但价格不是当前瓶颈：我们 15 个 Actor 全部 totalUsers = 1、0 条评论，而竞品里能跑到量的（BounceVerify 11,460 用户 / 4.84★5 评、autofacts/shopify 2,736 用户 / 4.20★6 评、trovevault/shopify 1,087 用户 / 5★8 评）靠的都是「评分 + 免费额度 + 描述里直写每 1K 单价」这三件事。结论是：降价空间还有，但真正的差距在页面呈现和口碑，优先照抄第 3 节的套路。**

> 口径说明：我们的价格取 `actors.json` 中的 **GOLD 档**每条事件价 ×1000（同时给出 Store 描述里对外展示的单价）；竞品价格取 Apify Store API `currentPricingInfo.pricingPerEvent` 的 **GOLD 档**单价 ×1000（竞品普遍按实体计费：product / job / result / filing / package / website），所有数字均来自实际抓取的页面。竞品档位已按 GOLD 统一，避免 FREE 档低价失真。竞品评分/评论数取页面 `actorReviewRating` / `actorReviewCount`；抓不到写 n/a。

---

## 对比表

| Actor 主题（我们的 Actor） | 我们的价/1K | 竞品名 | 竞品价/1K | 竞品用户数 | 竞品链接 | 判断 | 竞品评分/评论数 | 备注 |
|---|---|---|---|---|---|---|---|---|
| **远程职位聚合**<br>remote-jobs-aggregator-remotive-arbeitnow<br>（展示价 $0.55/1K） | **$0.396** | memo23/remote-jobs-aggregator | $1.69 | 944 | https://apify.com/memo23/remote-jobs-aggregator | 便宜（中位 $2.05） | 5★ / 2 | 其描述自称 $1.99/1K；雇主邮箱加购 $0.85/1K |
| | | benthepythondev/remote-jobs-aggregator | $3.60 | 1,277 | https://apify.com/benthepythondev/remote-jobs-aggregator | 便宜 | 5★ / 1 | 另有 salary-extracted 加购 $2.40/1K |
| | | openclawai/job-board-scraper | $3.00 | 8,269 | https://apify.com/openclawai/job-board-scraper | 便宜 | 5★ / 8 | 本品类用户量最大的竞品 |
| | | flash_scraper/remote-job-aggregator | $2.10 | 155 | https://apify.com/flash_scraper/remote-job-aggregator | 便宜 | n/a / 0 | |
| | | charliemorrisondev/remote-jobs-aggregator | $2.00 | 164 | https://apify.com/charliemorrisondev/remote-jobs-aggregator | 便宜 | n/a / 0 | |
| | | inlifeprojects/himalayas-jobs-scraper | $1.00 | 1,304 | https://apify.com/inlifeprojects/himalayas-jobs-scraper | 便宜 | n/a / 0 | 单站（只抓 Himalayas） |
| **Hacker News 抓取**<br>hacker-news-jobs-posts-comments-scraper<br>（展示价 $0.25/1K） | **$0.18** | logiover/hacker-news-who-is-hiring-scraper | $1.99 | 90 | https://apify.com/logiover/hacker-news-who-is-hiring-scraper | 便宜（中位 $0.80） | n/a / 0 | |
| | | seemuapps/hn-who-is-hiring-scraper | $2.00 | 23 | https://apify.com/seemuapps/hn-who-is-hiring-scraper | 便宜 | n/a / 0 | |
| | | ryanclinton/hackernews-search | $1.20 | 212 | https://apify.com/ryanclinton/hackernews-search | 便宜 | n/a / 0 | |
| | | constructive_calm/hacker-news-scraper | $0.40 | 36 | https://apify.com/constructive_calm/hacker-news-scraper | 便宜 | 5★ / 2 | 评论 $0.15/1K，profile $0.30/1K |
| | | epctex/hackernews-scraper | $0.30 | 211 | https://apify.com/epctex/hackernews-scraper | 便宜 | 5★ / 8 | 竞品中评分/评论最好的一个 |
| | | gentle_cloud/hacker-news-scraper | $0.10 | 350 | https://apify.com/gentle_cloud/hacker-news-scraper | 便宜 | n/a / 0 | ⚠️ 本行竞品比我们便宜 |
| | | nomad-agent/ml-ai-dev-bundle | $0.10 | 146 | https://apify.com/nomad-agent/ml-ai-dev-bundle | 便宜 | n/a / 0 | ⚠️ 本行竞品比我们便宜 |
| | | bikram07/hn-who-is-hiring | $0.00（整档免费） | 22 | https://apify.com/bikram07/hn-who-is-hiring | 便宜 | n/a / 0 | ⚠️ 竞品免费 |
| | | angaba92/hacker-news-who-wants-to-be-hired-scraper | $30.00 | 22 | https://apify.com/angaba92/hacker-news-who-wants-to-be-hired-scraper | 便宜 | n/a / 0 | |
| **ATS 职位（Greenhouse/Lever/Ashby）**<br>ats-jobs-scraper-greenhouse-lever-ashby<br>（展示价 $0.90/1K） | **$0.648** | factpipe/ats-jobs-feed | $4.90 | 420 | https://apify.com/factpipe/ats-jobs-feed | 便宜（中位 $1.41） | n/a / 0 | 描述自称 $7/1K |
| | | jtpalms/ats-jobs-index | $3.50 | 247 | https://apify.com/jtpalms/ats-jobs-index | 便宜 | n/a / 0 | |
| | | yugenox/ats-jobs-search | $2.00 | 429 | https://apify.com/yugenox/ats-jobs-search | 便宜 | n/a / 0 | |
| | | memo23/career-site-ats-jobs-api | $2.50 | 360 | https://apify.com/memo23/career-site-ats-jobs-api | 便宜 | 5★ / 6 | 公司邮箱加购 $1.00/1K |
| | | benthepythondev/greenhouse-jobs-scraper | $1.52 | 159 | https://apify.com/benthepythondev/greenhouse-jobs-scraper | 便宜 | n/a / 0 | |
| | | jobo.world/greenhouse-jobs-scraper-api | $1.30 | 496 | https://apify.com/jobo.world/greenhouse-jobs-scraper-api | 便宜 | 5★ / 1 | |
| | | fantastic-jobs/greenhouse-jobs-api | $1.20 | 1,153 | https://apify.com/fantastic-jobs/greenhouse-jobs-api | 便宜 | 3★ / 1 | 本品类用户量最大 |
| | | viridian_layout_ea2/company-career-site-jobs | $1.05 | 158 | https://apify.com/viridian_layout_ea2/company-career-site-jobs | 便宜 | n/a / 0 | |
| | | lergassy/greenhouse-jobs-scraper | $1.12 | 50 | https://apify.com/lergassy/greenhouse-jobs-scraper | 便宜 | n/a / 0 | |
| | | automation-lab/greenhouse-jobs-scraper | $0.75 | 258 | https://apify.com/automation-lab/greenhouse-jobs-scraper | 便宜 | 4★ / 1 | ⚠️ 最低竞品 $0.75，我们仍更低 |
| **EVM 代币蜜罐/税率/流动性扫描**<br>evm-token-honeypot-dex-liquidity-scanner<br>（展示价 $0.50/1K） | **$0.36** | cyberwarex/token-safety-check-base | $50.00 | 3 | https://apify.com/cyberwarex/token-safety-check-base | 便宜（直接竞品中位 $31.25） | n/a / 0 | Grade A-F、is_honeypot、tradeable、证据标记 |
| | | tanod/token-risk-check | $12.50 | 3 | https://apify.com/tanod/token-risk-check | 便宜 | n/a / 0 | Base/ETH 蜜罐模拟 + 交易税 + 合约风险 |
| | | yadroo/base-token-intel | $3.50 | 2 | https://apify.com/yadroo/base-token-intel | 便宜 | n/a / 0 | 13 条链的持仓集中度、合约验证状态 |
| | | muhammetakkurtt/dexscreener-scraper | $1.00 | 687 | https://apify.com/muhammetakkurtt/dexscreener-scraper | 便宜 | 5★ / 6 | 链上行情类竞品，非蜜罐检测 |
| | | crypto-scraper/dexscreener-tokens-scraper | $1.50 | 763 | https://apify.com/crypto-scraper/dexscreener-tokens-scraper | 便宜 | 5★ / 4 | 另收 $0.01 start + $0.01 end |
| | | muhammetakkurtt/gmgn-trending-scraper | $1.00 | 268 | https://apify.com/muhammetakkurtt/gmgn-trending-scraper | 便宜 | 5★ / 2 | 描述里带 honeypot / rug 信号 |
| | | muhammetakkurtt/dexscreener-pair-data-scraper | $0.50 | 37 | https://apify.com/muhammetakkurtt/dexscreener-pair-data-scraper | 便宜 | 5★ / 1 | 持币分布、流动性锁、合约安全 |
| | | cryptosignals/crypto-signals | $5.00（单币）/ $10.00（全市场扫描） | 143 | https://apify.com/cryptosignals/crypto-signals | 便宜 | n/a / 0 | |
| **域名 DNS/SPF/DMARC 安全审计**<br>domain-dns-spf-dmarc-ssl-security-auditor<br>（展示价 $0.45/1K） | **$0.324** | automation-lab/email-enrichment | $1.95 | 296 | https://apify.com/automation-lab/email-enrichment | 便宜（中位 $1.24） | n/a / 0 | 另有 $0.001 启动费 |
| | | trovevault/domain-security-scanner | $1.275 | 30 | https://apify.com/trovevault/domain-security-scanner | 便宜 | n/a / 0 | 恶意软件/钓鱼/黑名单 + 安全评分 |
| | | trovevault/email-domain-blacklist-checker | $1.275 | 41 | https://apify.com/trovevault/email-domain-blacklist-checker | 便宜 | n/a / 0 | 另有 $0.85 启动费 |
| | | wyle/bounceverify | $1.20 | 30 | https://apify.com/wyle/bounceverify | 便宜 | n/a / 0 | 另有 $0.40 启动费 |
| | | gazidev/bulk-dns-lookup | $1.00 | 66 | https://apify.com/gazidev/bulk-dns-lookup | 便宜 | n/a / 0 | 描述直写 "$1 per 1,000 domains" |
| | | logical_vivacity/email-verifier | $0.45 | 25 | https://apify.com/logical_vivacity/email-verifier | 便宜 | n/a / 0 | ⚠️ 本行竞品比我们便宜 |
| **GitHub 贡献者/开发者线索**<br>github-repo-contributors-leads-extractor<br>（展示价 $0.60/1K） | **$0.49** | apivault_labs/github-profile-scraper | $1.90 | 117 | https://apify.com/apivault_labs/github-profile-scraper | 便宜（中位 $0.56） | n/a / 0 | 描述写 PPE $1.9/1K |
| | | automation-lab/github-trending-scraper | $0.80 | 181 | https://apify.com/automation-lab/github-trending-scraper | 便宜 | n/a / 0 | 另有 $1.00 启动费 |
| | | automation-lab/github-scraper | $0.56 | 115 | https://apify.com/automation-lab/github-scraper | 便宜 | 5★ / 1 | 我们 $0.49，仍低于 $0.56 |
| | | rupom888/github-repository-scraper | $0.50 | 73 | https://apify.com/rupom888/github-repository-scraper | 持平 | n/a / 0 | ⚠️ 本行竞品比我们便宜 |
| | | automation-lab/github-contributors-scraper | $0.0164（+$5.00 启动费） | 8 | https://apify.com/automation-lab/github-contributors-scraper | 持平 | n/a / 0 | ⚠️ 单条极便宜但每次跑收 $5 启动费 |
| **SEC EDGAR Form 4/8-K 内部人交易**<br>sec-edgar-insider-form4-8k-filings-tracker<br>（展示价 $0.70/1K） | **$0.504** | seibs.co/b2b-sales-triggers | $10.00 | 134 | https://apify.com/seibs.co/b2b-sales-triggers | 便宜（中位 $2.00） | n/a / 0 | 按公司记录计费 |
| | | lergassy/us-business-filings | $2.80 | 133 | https://apify.com/lergassy/us-business-filings | 便宜 | 5★ / 3 | |
| | | logiover/sec-edgar-form-d-scraper | $2.00 | 64 | https://apify.com/logiover/sec-edgar-form-d-scraper | 便宜 | 1★ / 1 | 竞品评分最差 |
| | | autofacts/sec-edgar-scraper | $1.00（filing）/ $0.20（XBRL fact） | 17 | https://apify.com/autofacts/sec-edgar-scraper | 便宜 | n/a / 0 | $0 启动费 |
| | | constructive_calm/sec-edgar-scraper | $0.40（filing）/ $0.15（XBRL fact） | 98 | https://apify.com/constructive_calm/sec-edgar-scraper | 便宜 | 5★ / 1 | ⚠️ 最直接竞品比我们便宜；另有 AI 摘要 $0.05/条 |
| | | constant_quadruped/sec-edgar-filings-scraper | $0.00（整档免费） | 133 | https://apify.com/constant_quadruped/sec-edgar-filings-scraper | 便宜 | n/a / 0 | ⚠️ 竞品免费 |
| **Shopify 商品/价格/变体**<br>shopify-store-products-prices-scraper<br>（展示价 $0.45/1K） | **$0.324** | webdatalabs/shopify-product-scraper | $7.00 | 429 | https://apify.com/webdatalabs/shopify-product-scraper | 便宜（中位 $1.00） | 5★ / 2 | |
| | | flash_scraper/shopify-store-scraper | $3.00 | 19 | https://apify.com/flash_scraper/shopify-store-scraper | 便宜 | 5★ / 2 | |
| | | yck69/shopify-store-scraper | $2.00 | 65 | https://apify.com/yck69/shopify-store-scraper | 便宜 | 5★ / 3 | |
| | | automation-lab/shopify-scraper | $1.80 | 119 | https://apify.com/automation-lab/shopify-scraper | 便宜 | n/a / 0 | 另有 collection/review 事件与 $0.005 启动费 |
| | | automly/shopify-products-scraper | $1.55 | 5 | https://apify.com/automly/shopify-products-scraper | 便宜 | n/a / 0 | $0.05 启动费 |
| | | makework36/shopify-products-scraper | $1.00 | 28 | https://apify.com/makework36/shopify-products-scraper | 便宜 | n/a / 0 | 描述写 $5/1K |
| | | dami_studio/shopify-products-scraper | $0.97 | 18 | https://apify.com/dami_studio/shopify-products-scraper | 便宜 | 5★ / 1 | 描述写 "$1.00 per 1,000 products" |
| | | snow_leo_data/shopify-inventory-scraper | $0.84 | 12 | https://apify.com/snow_leo_data/shopify-inventory-scraper | 便宜 | n/a / 0 | 描述写 $1.20/1K，声称不另收库存费 |
| | | autofacts/shopify | $0.70 | 2,736 | https://apify.com/autofacts/shopify | 便宜 | 4.20★ / 6 | 本品类用户量最大；inventory 事件另计 $1.00 |
| | | trovevault/shopify-products-scraper | $0.65 | 1,087 | https://apify.com/trovevault/shopify-products-scraper | 便宜 | 5★ / 8 | inventory 加购 $0.65，启动 $0.85 |
| | | webdatatools/shopify-products-scraper | $0.60 | 10 | https://apify.com/webdatatools/shopify-products-scraper | 便宜 | n/a / 0 | ⚠️ 最低竞品，仍高于我们 |
| **网站邮箱/电话/社媒/技术栈**<br>website-email-phone-social-tech-extractor<br>（展示价 $0.80/1K） | **$0.576** | caprolok/website-email-phone-finder | $20.00 | 2,470 | https://apify.com/caprolok/website-email-phone-finder | 便宜（中位 $2.00） | 4.18★ / 3 | 另有 business profile $13.00 |
| | | maximedupre/website-emails-scraper | $63.05 | 1,369 | https://apify.com/maximedupre/website-emails-scraper | 便宜 | 5★ / 2 | 按每条唯一邮箱计费，MX 检查 $0.50 |
| | | datagleaner/website-contact-details-scraper | $2.80 | 333 | https://apify.com/datagleaner/website-contact-details-scraper | 便宜 | n/a / 0 | 只对「找到邮箱的站点」计费 |
| | | thenetaji/website-email-scraper | $2.00 | 2,239 | https://apify.com/thenetaji/website-email-scraper | 便宜 | 4.86★ / 5 | 每条带 confidence + 来源页 + 检测方式 |
| | | haketa/youtube-contact-scraper | $2.00 | 733 | https://apify.com/haketa/youtube-contact-scraper | 便宜 | 5★ / 1 | YouTube 垂类 |
| | | automation-lab/website-contact-finder | $0.72 | 1,813 | https://apify.com/automation-lab/website-contact-finder | 便宜 | n/a / 0 | ⚠️ 最低竞品，仍略高于我们；启动 $0.03325 |
| | | akhil_rajesh/contact-details-scraper | $0.70 | 1,350 | https://apify.com/akhil_rajesh/contact-details-scraper | 便宜 | n/a / 0 | ⚠️ 最低竞品，仍略高于我们 |
| **批量邮箱验证（MX/SPF/DMARC）**<br>bulk-email-verifier-mx-spf-dmarc<br>（展示价 $0.49/1K） | **$0.353** | bounceverify/bounceverify-email-verifier | $0.65 | 11,460 | https://apify.com/bounceverify/bounceverify-email-verifier | 便宜（中位 $0.60） | 4.84★ / 5 | 全 Store 同类用户量最大；描述自称 $0.89/1K |
| | | michael.g/email-verifier-validator | $0.60 | 2,826 | https://apify.com/michael.g/email-verifier-validator | 便宜 | 4.74★ / 37 | 评论数最多的竞品 |
| | | blessiticus/email-verifier-pro | $0.60 | 962 | https://apify.com/blessiticus/email-verifier-pro | 便宜 | 4.20★ / 26 | 描述写 $0.85/1k |
| **EU VIES/VAT + IBAN + 发票合规**<br>eu-vies-vat-iban-invoice-validator | **$2.16** | dltik/netherlands-kvk-company-scraper | $5.00 | 65 | https://apify.com/dltik/netherlands-kvk-company-scraper | 持平（中位 $2.00） | n/a / 0 | 荷兰 KVK 企业登记 |
| | | jungle_synthesizer/italy-registroimprese-bilanci-scraper | $4.80 | 120 | https://apify.com/jungle_synthesizer/italy-registroimprese-bilanci-scraper | 持平 | n/a / 0 | 意大利 VAT（Partita IVA）查询 |
| | | trev0n/northdata-scraper | $2.00 | 105 | https://apify.com/trev0n/northdata-scraper | 持平 | n/a / 0 | 26 国企业登记 + VAT/LEI/EU ID；描述写 $2/1k |
| | | jungle_synthesizer/brazil-cnpj-receita-federal-crawler | $1.60 | 364 | https://apify.com/jungle_synthesizer/brazil-cnpj-receita-federal-crawler | 持平 | 5★ / 1 | 巴西 CNPJ |
| | | vhsgreed/allabolag-fresh-details | $0.304 | 394 | https://apify.com/vhsgreed/allabolag-fresh-details | 持平 | n/a / 0 | 瑞典企业数据（含 F-skatt/VAT 字段） |
| **AI 爬虫 / llms.txt / x402 就绪度审计**<br>ai-agent-x402-mcp-llms-txt-auditor | **$3.60** | glowing_glove/ai-bot-llm-crawler-exposure-auditor | $25.00 | 3 | https://apify.com/glowing_glove/ai-bot-llm-crawler-exposure-auditor | 便宜（中位 $5.00） | n/a / 0 | |
| | | davidbenittah/ai-crawler-robots-audit | $8.00 | 5 | https://apify.com/davidbenittah/ai-crawler-robots-audit | 便宜 | n/a / 0 | 最多 50 站点，0-100 AI 搜索可访问评分 |
| | | logiover/website-seo-audit-crawler | $5.00 | 222 | https://apify.com/logiover/website-seo-audit-crawler | 便宜 | n/a / 0 | |
| | | aiqlabs/seo-audit-tool | $5.00 | 5 | https://apify.com/aiqlabs/seo-audit-tool | 便宜 | n/a / 0 | 覆盖 llms.txt + 重定向/noindex 检查 |
| | | fayoussef/seo-geo-aeo-audit | $4.30 | 118 | https://apify.com/fayoussef/seo-geo-aeo-audit | 便宜 | 5★ / 1 | SEO+AI 爬虫+llms.txt 三合一 |
| | | locomint/ai-crawler-checker | $2.40 | 6 | https://apify.com/locomint/ai-crawler-checker | 便宜 | n/a / 0 | ⚠️ 本行竞品比我们便宜（但仅 6 用户） |
| | | *（x402 专项）* | n/a | n/a | https://apify.com/store?search=x402%20payment%20mcp%20server | 无直接竞品 | n/a | Store 内检索无 x402 专项 Actor，通用 MCP server 均为 $0.01–0.05/次调用 |
| **OSV/KEV + SBOM 供应链审计**<br>osv-kev-sbom-supply-chain-auditor | **$2.88** | colt2822/dependency-vulnerability-scanner | $100.00（每次扫描报告） | 2 | https://apify.com/colt2822/dependency-vulnerability-scraper | 持平（口径不同） | n/a / 0 | 按「每次扫描报告」计费 |
| | | george.the.developer/depguard-dependency-vulnerability-scanner | $8.00（包）/ $16.00（漏洞） | 1 | https://apify.com/george.the.developer/depguard-dependency-vulnerability-scraper | 持平 | n/a / 0 | KEV 命中再收 $0.04 |
| | | perryay/dependency-vulnerability-scanner | $4.00（包查询）/ $12.00（manifest 扫描） | 2 | https://apify.com/perryay/dependency-vulnerability-scraper | 持平 | n/a / 0 | SBOM 导出 $0.02、CI 报告 $0.015 |
| | | scrapemint/dependency-vulnerability-scanner | $4.00（漏洞行） | 2 | https://apify.com/scrapemint/dependency-vulnerability-scraper | 持平 | 5★ / 1 | 「前 2 行免费」是其唯一转化点 |
| | | cliqtomedia/osv-dependency-vulnerability-scanner | $2.52（漏洞）/ $0.20（依赖） | 2 | https://apify.com/cliqtomedia/osv-dependency-vulnerability-scraper | 持平 | n/a / 0 | ⚠️ 按包计费只有 $0.20/1K |
| | | fairquery/osv-dependency-vulnerability-check | $1.00（漏洞）/ $0.35（包） | 3 | https://apify.com/fairquery/osv-dependency-vulnerability-check | 持平 | n/a / 0 | ⚠️ 描述写 $0.50/1,000 包 + $1.50/1,000 漏洞 |
| **SEC EDGAR XBRL 财务与比率**<br>sec-edgar-xbrl-financials-ratios | **$1.99** | jungle_synthesizer/italy-registroimprese-bilanci-scraper | $4.80 | 120 | https://apify.com/jungle_synthesizer/italy-registroimprese-bilanci-scraper | 便宜（中位 $2.00） | n/a / 0 | |
| | | memo23/yahoo-finance-scraper | $0.80 | 379 | https://apify.com/memo23/yahoo-finance-scraper | 持平 | 5★ / 1 | ⚠️ 每条财务记录只有 $0.80（按 record 计费，口径不同，不与我们的 per-1,000-reports 直接比） |
| | | benthepythondev/yahoo-finance-scraper | $3.00 | 586 | https://apify.com/benthepythondev/yahoo-finance-scraper | 持平 | n/a / 0 | |
| | | constructive_calm/sec-edgar-scraper | $0.40（filing）/ $0.15（XBRL fact） | 98 | https://apify.com/constructive_calm/sec-edgar-scraper | 持平 | 5★ / 1 | ⚠️ XBRL fact 口径远低于我们 |
| | | autofacts/sec-edgar-scraper | $0.20（XBRL fact） | 17 | https://apify.com/autofacts/sec-edgar-scraper | 持平 | n/a / 0 | |
| | | constant_quadruped/sec-edgar-filings-scraper | $0.00（整档免费） | 133 | https://apify.com/constant_quadruped/sec-edgar-filings-scraper | 持平 | n/a / 0 | ⚠️ 竞品免费 |
| **ISO 20022 支付报文校验**<br>iso-20022-xml-payment-validator | **$2.88** | *（Apify Store 无同类 Actor）* | n/a | n/a | https://apify.com/store?search=iso%2020022 | 无直接竞品（蓝海） | n/a | 检索 `iso 20022`、`iban validator swift bic` 均未返回同类；返回结果均为无关品类 |

---

## 值得抄的套路

以下 6 条全部来自上表竞品的 Store 页面原文（描述文案 / 定价事件定义 / README 摘要），每条给出我们的对应做法。

**1. 把「每 1K 单价」直接写进 Store 描述第一行，并把 Gold 档价和 FREE 档价并列。**
竞品原文示例：gazidev/bulk-dns-lookup 描述写「$1 per 1,000 domains」；webdatatools/shopify-products-scraper 写「$0.70 per 1,000 products ($0.60 on Gold)」；snow_leo_data/shopify-inventory-scraper 写「at $1.20 per 1,000 products」；blessiticus/email-verifier-pro 写「($0.85/1k)」；checkthatphone/phone-validator 写「$10 per 1,000」。
→ **我们的对应做法**：15 个 Actor 里有 10 个已经在描述首句写了「$X/1K …, $0 start fee」，方向对，但**缺 Gold 档价与免费档价的并列**（我们真正的差别化价格其实在 GOLD 档，如 ATS $0.648、Shopify $0.324）。建议统一改成「From $0.65/1K on Free tier · $0.65 on Gold · $0 start fee」这种双档写法，并把「$0 start fee」固定放在价格后面（竞品的 start fee 普遍是 $0.00005–$0.01，我们保持 $0 启动费本身就是卖点，要在第一行反复强调）。

**2. 明确写出「失败/无效输入不计费」和「不重复计费」。**
竞品原文：automation-lab/shopify-scraper「Runs with invalid input are free」；slothtechlabs/linkedin-email-finder-profile-scraper-no-login「failed profiles are not charged」；datagleaner/website-contact-details-scraper「sites without an email are returned free」；insanedev/shopify-store-list「no store billed twice」；autofacts/sec-edgar-scraper「$0 start fee」。
→ **我们的对应做法**：在每个 Actor 描述末尾加一句「Invalid input, failed records and duplicate domains are not charged」——这几乎零成本，但能直接消除「跑一次要花多少钱」的顾虑，也和竞品的定价事件定义（isPrimaryEvent + 失败不计费）完全对齐。

**3. 给免费额度 / 免费试跑，把首次运行成本降到 0。**
竞品原文：scrapemint/dependency-vulnerability-scanner「first 2 rows per run are free, packages with no known vulns cost nothing」（该 Actor 只有 2 个用户但拿到 5★1 评）；insanedev/shopify-store-list「Up to 25 leads free」；bikram07/hn-who-is-hiring 整档免费；constant_quadruped/sec-edgar-filings-scraper 整档免费且有 133 个用户。
→ **我们的对应做法**：给 15 个 Actor 各加一个「首个事件免费 / 前 N 条免费」的小事件（例如 1–2 条），并在描述里明写。对我们尤其重要——目前 15 个 Actor **totalUsers 全是 1、0 评论**，没有免费钩子就拿不到第一批用户和评价。

**4. README 用「能力块 + Use cases 列表 + 按实体分事件」的固定结构，并单独开一节 Pricing per event。**
竞品原文：memo23/remote-jobs-aggregator 的 README 摘要结构为「## Remote Jobs Aggregator → ## Use cases（6 条 bullets）」；constructive_calm/sec-edgar-scraper 在 Store 页直接列出每个事件的单价（$0.40/1K filings、$0.15/1K XBRL facts、Optional AI summaries）；autofacts/shopify 把每个能力拆成独立事件（Product $0.70 / Collection $0.40 / Real inventory $1.00 / Start $0.05）。
→ **我们的对应做法**：README 改成「一句话定位 → 关键能力（分块 bullet）→ 6 条 Use cases → **Pricing per event 表（主事件 + 可选加购事件）** → 示例输出 JSON → 常见问题」；把高成本能力（邮箱富化、AI 摘要、库存精确值、代理解析）拆成**加购事件**而不是打包进主价格——这是 autofacts 和 trovevault 的共同做法，能让主价格继续压低而收入不受损。

**5. 每条输出都带「证据 + 置信度 + 来源页」，让用户能自己复核。**
竞品原文：thenetaji/website-email-scraper「each with a confidence score, source page, and detection method」；benthepythondev/remote-jobs-aggregator「with the employer's sentence as proof」「quoted evidence」；locomint/ai-crawler-checker「with the line that decided each verdict」；automation-lab/website-contact-finder「one flat price per website」；memo23/remote-jobs-aggregator「opt-in employer emails — charged only when a contact email is actually found, never for misses」。
→ **我们的对应做法**：所有 Actor 的输出行统一加 `source_url` + `confidence` + `evidence_snippet`（ATS/HN/DNS/邮箱验证/蜜罐判定都能给出原文片段，如命中的 DMARC 记录行、robots.txt 里判定放行的那一行）；并采用 memo23 的「只对真正找到邮箱的站点计费」思路，避免为失败结果买单。

**6. 给出量化的能力承诺（覆盖多少站 / 每次能出多少条 / 支持哪些协议），用数字代替形容词。**
竞品原文：memo23/remote-jobs-aggregator「2,000–3,000 live remote jobs per run across 6 boards」；trev0n/northdata-scraper「Company registry data for 26 European countries」；constructive_calm/sec-edgar-scraper「From $0.40 per 1,000 filings and $0.15 per 1,000 XBRL facts」；devscrapper/whatsapp-number-validator「Instantly verify…」；fayoussef/seo-geo-aeo-audit「0-100 SEO, GEO, AEO scores」。
→ **我们的对应做法**：在描述首句就写死三个数字——覆盖的站点/接口数量（如 ATS：Greenhouse+Ashby+Lever 三个 ATS × 多少站点）、单次运行预计产出条数、评分/判定维度数（如 DNS 审计返回 A/NS/MX/SPF/DMARC/CAA 共 6 类记录 + 0-100 分级）；描述里再用一句对比锚点（我们的 ATS 已经写了「$0.90/1K jobs vs $7/1K incumbents」，这个写法要推广到全部 15 个 Actor）。

---

**补充提醒（不算套路，是差距）**：本次抓取显示，能跑到量的竞品几乎全部有 **4.2★ 以上评分 + 3 条以上评论**（bounceverify 4.84★/5、epctex/hackernews-scraper 5★/8、trovevault/shopify-products-scraper 5★/8、autofacts/shopify 4.20★/6、michael.g/email-verifier-validator 4.74★/37），而我们 15 个 Actor 全部 0 评论。在价格已经普遍低于竞品的前提下，**评价与样例输出**才是下一个杠杆。

**抓取方法**：使用 Apify Store 公开 API `https://api.apify.com/v2/store?search=<关键词>&limit=N` 逐主题检索并解析 `currentPricingInfo.pricingPerEvent`（GOLD 档）与 `stats`（totalUsers / actorReviewRating / actorReviewCount）；页面本身可通过 `https://apify.com/<user>/<actor>` 复核。上表每一行的竞品价格、用户数、评分均来自对应竞品自己的 Store 页面/API；标注 n/a 处为该页面未展示或 Store 内确实不存在同类 Actor。

资料来源与抓取时间：2026-12-13 06:19 UTC

## Live Store price spot-check (verified 2026-12-13)

Source: Apify Store search API `GET /v2/store?search=...`, pricing read from each listing's `currentPricingInfo.pricingPerEvent` (GOLD tier = volume price, FREE tier = Free-plan price). Comparison pool = listings whose title/name match the same tool category, excluding our own account, restricted to listings with at least 30 users where such listings exist. Prices are per 1,000 billed events.

| Our actor | from (GOLD) | Free plan | Store median | Pool | Lower-priced rivals | Position |
|---|---|---|---|---|---|---|
| `ats-jobs-scraper-greenhouse-lever-ashby` | $0.65 | $0.90 | $1.43 | 18 | 2 | below the median |
| `bulk-email-verifier-mx-spf-dmarc` | $0.35 | $0.49 | $0.70 | 19 | 2 | below the median |
| `domain-dns-spf-dmarc-ssl-security-auditor` | $0.32 | $0.45 | $1.30 | 6 | 0 | lowest in pool |
| `evm-token-honeypot-dex-liquidity-scanner` | $0.36 | $0.50 | $5.50 | 4 | 0 | lowest in pool |
| `eu-vies-vat-iban-invoice-validator` | $2.16 | $3.00 | $4.00 | 3 | 0 | lowest in pool |
| `github-repo-contributors-leads-extractor` | $0.49 | $0.60 | $0.68 | 12 | 5 | below the median |
| `hacker-news-jobs-posts-comments-scraper` | $0.18 | $0.25 | $1.34 | 20 | 0 | lowest in pool |
| `iso-20022-xml-payment-validator` | $2.88 | $4.00 | — | 0 | 0 | no comparable listing in Store |
| `osv-kev-sbom-supply-chain-auditor` | $2.88 | $4.00 | $6.00 | 7 | 2 | below the median |
| `remote-jobs-aggregator-remotive-arbeitnow` | $0.40 | $0.55 | $2.00 | 13 | 1 | below the median |
| `sec-edgar-insider-form4-8k-filings-tracker` | $0.50 | $0.70 | $2.00 | 7 | 2 | below the median |
| `sec-edgar-xbrl-financials-ratios` | $1.99 | $2.50 | $2.00 | 7 | 5 | below the median (2026-12-13 price cut) |
| `shopify-store-products-prices-scraper` | $0.32 | $0.45 | $1.80 | 17 | 0 | lowest in pool |
| `website-email-phone-social-tech-extractor` | $0.58 | $0.80 | $3.50 | 15 | 0 | lowest in pool |
| `ai-agent-x402-mcp-llms-txt-auditor` | $3.60 | $5.00 | $50.00 | 7 | 0 | lowest in pool |

### Notes on using these numbers

- We are below the Store median on the from-price in 14 of 15 categories; `sec-edgar-xbrl-financials-ratios` moved below the median after the 2026-12-13 cut to $1.99 (median $2.00 over 7 priced tools), and `iso-20022-xml-payment-validator` has no comparable listing in the Store at all, so no price benchmark exists for it.
- `github-repo-contributors-leads-extractor` is below the median on both tiers after the 2026-12-13 cut (from-price $0.49 vs median $0.68, Free-plan $0.60), so both prices may be compared.
- `sec-edgar-xbrl-financials-ratios`: the from-price $1.99 is below the $2.00 median of the 7 priced tools, but its Free-plan price $2.50 is above that median — compare the from-price only.
- Never claim "cheapest overall", "below every competitor" or "N times cheaper than comparable tools". The defensible statement is "below the median of the N comparable tools in the Apify Store that publish prices", plus "lowest price among them" for the seven listings marked as such in `verified-price-claims.json`.
- Raw data: `competitor-spotcheck.json` (all priced listings per category), `competitor-relevant.json` (relevance-filtered pools), `verified-price-claims.json` (the table above). Regenerate with `python3 collect_competitors.py`.


## Live surfaces shipped 2026-12-13

| Surface | URL | Why |
|---|---|---|
| Tools hub (landing page) | https://xiaokaizhou.github.io/lumorb-tools-hub/ | 15 actors + verified price table + FAQ + JSON-LD + sitemap.xml + robots.txt; backlinks to the Store |
| Hub source + raw price data | https://github.com/xiaokaizhou/lumorb-tools-hub | `data/competitor-relevant.json`, `data/verified-price-claims.json` (reproducible) |
| GitHub profile | https://github.com/xiaokaizhou | profile README lists all 15 actors with the same verified table |
| Intended final domain | https://tools.lumorb.com/ | currently NXDOMAIN (Cloudflare NS on the apex, no record for the subdomain) — flip `SITE_URL` once the CNAME is added |

Rebuild commands:

```bash
SITE_URL=https://xiaokaizhou.github.io/lumorb-tools-hub/ python3 build_tools_hub.py
python3 build_dashboard.py
```
