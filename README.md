<p align="center">
  <img alt="mu-travel-time — Web Travel Itinerary Planner" src="assets/default-banner.png" width="100%">
</p>

# 🧳 mu-travel-time · 网页式旅行攻略规划师
> AI travel itinerary planner: turn one sentence into an itinerary draft and a travel itinerary webpage — attraction, hotel, and ticket prices come from the official Meituan Travel API, route distances from the official AMap API, and anything unverifiable is labeled honestly.

**English** | [中文](README_CN.md) | [🌐 Landing Page](https://muippt.github.io/mu-travel-time/)

[![WeChat](https://img.shields.io/badge/muippt-07C160?logo=wechat&logoColor=white)](https://mp.weixin.qq.com/s/YLtXENt_7WzO2DgJCFUtPA)
[![Xiaohongshu](https://img.shields.io/badge/muippt-FF2442?logo=xiaohongshu&logoColor=white)](https://xhslink.com/m/ESxtgUNMdl)
[![Book](https://img.shields.io/badge/Book-Visual%20Team%20Management-BBDDE5?logo=bookstack&logoColor=white)](https://item.m.jd.com/product/14547345.html)<br>
[![License: MIT](https://img.shields.io/badge/License-MIT-2F6F5E.svg)](LICENSE)
[![Version: v2.0](https://img.shields.io/badge/Version-v2.0-A34D32.svg)](https://github.com/muippt/mu-travel-time/releases)
[![74 Design Systems](https://img.shields.io/badge/Design%20Systems-74-8A6A4F.svg)](references/design-systems/INDEX.md)

---

### 💡 Usage Examples
- 🏙️ **Weekend City Break** — Turn a free weekend and your interests into a practical day-by-day itinerary.
- 👨‍👩‍👧 **Family Holiday** — Balance travelers, budget, hotel areas, and an easygoing schedule.
- 🚗 **Self-Drive Adventure** — Order stops and let the AMap API add real driving distances and times between them.
- 💰 **Budget Comparison** — Compare economy, comfort, and premium options with real Meituan Travel prices before choosing where to save or splurge.

---

### 🧳 Real Example
**A real Southern Xinjiang road-trip page** — From one request to an 11-day, 2,950 km Southern Xinjiang itinerary page—day-by-day plan, departure options from three cities, sights, photo spots and budget, all in one page.

👉 [Download the real example page (Southern Xinjiang road trip, offline bundle, unzip and open the HTML)](https://muippt.github.io/mu-travel-time/showcase/nanjiang-roadtrip.zip)

---

### ✨ Core Highlights
#### 🔌 Meituan Travel × AMap Official APIs
Real hotel, ticket, and attraction prices with bookable links, plus driving distances and times between attractions; without keys it automatically falls back to live search, and anything unverifiable is labeled honestly.
#### 🧳 One Conversation, Two Keepable Results
Get an editable itinerary and a single-file itinerary webpage from one conversation; confirm the draft before design begins.
#### 🎨 Give Every Trip Its Own Visual Voice
Shape each itinerary webpage with Intent, Signature, and Constraint, using 74 brand design systems as references rather than fixed templates.
#### 📱 Open Locally, Share Only When You Want
Open the self-contained itinerary webpage locally without building; publish to GitHub Pages, Tencent Cloud, or any static host you already use only when you want a mobile link.

---

### 📌 Comparison
| Dimension | 🧳 mu-travel-time | Manual Travel Planning | Generic AI-Generated Itinerary |
| --- | --- | --- | --- |
| Deliverables | Markdown + single-file HTML | Manual notes and files | Usually text only |
| Current Information | Meituan Travel × AMap APIs / live search / Unverified labels | Manual research | Model-dependent |
| Visual Design | 74 references + 7 review categories | Separate design tools | Plain or generic output |
| Opening and Sharing | Local, no build; optional multi-platform hosting | Tool-dependent | Often needs another tool |

---

### 🚀 Workflows
| Workflow | Scenario | Trigger |
| --- | --- | --- |
| **Five-Stage Travel Planning Pipeline** | Five details → research → confirmed draft → designed itinerary webpage | `Plan a three-day Hangzhou trip.` |
| **Live Research with Graceful Fallbacks** | Official APIs or live search; unresolved facts marked Unverified | `Check Beijing hotel and ticket prices.` |
| **Design-Led Itinerary Webpage Generation** | Confirmed draft → design references → self-contained HTML + review | `Turn my confirmed draft into an itinerary webpage.` |
| **Local Preview and Optional Sharing** | Open both outputs locally; deploy only on request | `Open locally; publish only if I ask.` |

---

### ☁️ Deploy & Share
The single-file HTML needs no build — drop it in as `index.html` on any static host you already use and get a mobile-shareable link in one step. No platform sign-up is required, and local use works without any account.

| Platform | Best for |
| --- | --- |
| GitHub Pages | You already have a GitHub repository |
| Tencent Cloud development platform static hosting | Fast access in China; one-click deploy for WorkBuddy / CodeBuddy users |
| Alibaba Cloud OSS static hosting | You already have an Alibaba Cloud account |
| Gitee Pages | A China-friendly alternative when you already use Gitee |

---

### ⚙️ Technical Specs
| Item | Description |
| --- | --- |
| Type | AI travel-planning Skill for trips within China |
| Runtime | AI assistant with Skills and live web search; Python 3 only for the optional route helper; no build |
| Input | Natural-language requests with destination, dates or duration, travelers, preferences, and origin |
| Output | Markdown itinerary + single-file HTML itinerary webpage; optional static hosting URL |
| Data Sources | Meituan Travel official API (optional) / AMap Web Service API (optional) / live-search fallback |

---

### 🛠️ Quick Start
1. **Clone the repository** — Download the Skill and its design references.
   ```bash
   git clone https://github.com/muippt/mu-travel-time.git
   ```
2. **Install and verify** — Copy it into your Skills directory, reload your agent, then check availability.
   ```bash
   mkdir -p ~/.claude/skills
   cp -R mu-travel-time ~/.claude/skills/mu-travel-time
   ```
   ```text
   List my available skills.
   ```
   Optional: `MEITUAN_HT_TOKEN` for Meituan Travel hotel and ticket data; `AMAP_KEY` for route distances and times.
   Without credentials, the Skill automatically falls back to live search or descriptive route guidance.
3. **Start planning** — Request a trip or generate an itinerary webpage from your confirmed draft.
   ```text
   Plan a three-day Hangzhou trip.
   Turn my confirmed draft into a single-file itinerary webpage and open it locally.
   ```
   When you need an online link, just say `Help me publish it to Tencent Cloud.`

---

### 🔒 Security & Privacy
- **Local and private:** outputs stay in your working directory; no analytics, tracking, or usage-data collection.
- **Controlled requests:** search and optional APIs receive relevant travel queries only; credentials come from environment variables.
- **Optional deployment:** hosting happens only on explicit request, with your own account on any platform; local use needs no hosting account.

---

### ⭐ Star History

If mu-travel-time saved you an evening of itinerary planning, a Star helps more travelers find it.

[![Star History Chart](assets/star-history.png)](https://www.star-history.com/?repos=muippt%2Fmu-travel-time&type=date)

> One Star puts this AI travel itinerary planner in front of more travelers.

---

### 👤 About the Author

🎓 Signatory Author of Tsinghua University Press / 2026 Dangdang Influential Author / AI & Large Model Business HR Specialist at a Leading Tech Company / National Level-1 HR Manager / Level-2 Psychological Counselor / Self-taught Designer

📚 Author of [*Visual Team Management*](https://item.m.jd.com/product/14547345.html). Clients include ByteDance, Tencent, Baidu, China Mobile, SMG, BOE…

💡 [WeChat Official Account](https://mp.weixin.qq.com/s/YLtXENt_7WzO2DgJCFUtPA) / [Xiaohongshu](https://xhslink.com/m/ESxtgUNMdl): muippt

---

### 📄 License & Acknowledgments
[MIT](LICENSE) © 2026 木老师 / muippt

- The 74 brand design-token sets in `references/design-systems/` originate from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md), also under the MIT License. Their original format is preserved; see [NOTICE](NOTICE).
- Brand names and design-token analyses are provided for design reference only. All brand names and trademarks belong to their respective owners; inclusion does not imply affiliation or endorsement.

> Note: Much of this project was co-created with AI assistance. If you believe your work has been used without proper attribution, please open an issue.
