<p align="center">
  <img alt="mu-travel-time · 网页式旅行攻略规划师" src="assets/default-banner.png" width="100%">
</p>

# 🧳 mu-travel-time · 网页式旅行攻略规划师
> AI 旅行攻略规划师：一句话生成攻略草稿与旅行攻略网页，景点、酒店、门票价格走美团酒旅官方 API，路线距离走高德地图官方 API，查不到的如实标注。

[English](README.md) | **中文** | [🌐 在线主页](https://muippt.github.io/mu-travel-time/)

[![微信公众号](https://img.shields.io/badge/muippt-07C160?logo=wechat&logoColor=white)](https://mp.weixin.qq.com/s/YLtXENt_7WzO2DgJCFUtPA)
[![小红书](https://img.shields.io/badge/muippt-FF2442?logo=xiaohongshu&logoColor=white)](https://xhslink.com/m/ESxtgUNMdl)
[![书籍](https://img.shields.io/badge/书籍-图解团队管理-BBDDE5?logo=bookstack&logoColor=white)](https://item.m.jd.com/product/14547345.html)<br>
[![License：MIT](https://img.shields.io/badge/License-MIT-2F6F5E.svg)](LICENSE)
[![版本：v2.0](https://img.shields.io/badge/Version-v2.0-A34D32.svg)](https://github.com/muippt/mu-travel-time/releases)
[![74 个品牌设计系统](https://img.shields.io/badge/Design%20Systems-74-8A6A4F.svg)](references/design-systems/INDEX.md)

---

### 💡 使用场景示例
- 🏙️ **周末城市短途游** — 把空闲周末和兴趣偏好变成可执行的逐日行程。
- 👨‍👩‍👧 **家庭亲子假期** — 统筹人数、预算、住宿区域和轻松不赶路的安排。
- 🚗 **自驾沿途探索** — 顺序规划停靠点，高德地图 API 算好景点间距离与用时。
- 💰 **多档预算比较** — 比较经济、舒适、高端三档方案，酒店门票用美团酒旅真实价格，再决定预算分配。

---

### 🧳 真实案例
**一份真实的南疆自驾攻略网页** — 用户只说了一句需求，AI 便生成了这份 11 天、2,950 km 的南疆自驾攻略网页——逐日行程、三地出发方案、景点与机位、预算全部在内。

👉 [下载真实案例网页（南疆自驾攻略，离线包，解压后双击 HTML 即可打开）](https://muippt.github.io/mu-travel-time/showcase/nanjiang-roadtrip.zip)

---

### ✨ 核心亮点
#### 🔌 美团酒旅 × 高德地图官方 API
酒店、门票、票务真实价格与可预订链接，景点间驾车距离与用时；无 Key 自动降级联网搜索，查不到的如实标注「未查证」。
#### 🧳 一次对话，留下两份成果
一次对话生成可编辑攻略草稿与单文件攻略网页，草稿确认后再设计。
#### 🎨 让每趟旅行拥有自己的视觉性格
先定设计意图、标志与约束，参考 74 品牌库而非固定模板。
#### 📱 本地即开，想分享时再分享
攻略网页免构建本地打开，可选上线 GitHub Pages、腾讯云等静态托管，想分享时再分享。

---

### 📌 与同类工具对比
| 维度 | 🧳 mu-travel-time | 手工做攻略 | 普通 AI 生成攻略 |
| --- | --- | --- | --- |
| 交付成果 | Markdown + 单文件 HTML | 手动整理笔记与文件 | 通常只有文字 |
| 时效信息 | 美团酒旅 × 高德官方 API / 联网搜索 / 未查证标注 | 手动查找核对 | 取决于模型 |
| 视觉设计 | 74 个设计参考 + 7 类质检 | 另用设计工具 | 纯文本或通用页面 |
| 打开与分享 | 本地免构建；可选多平台上线 | 取决于工具 | 常需换个工具 |

---

### 🚀 核心工作流
| 工作流 | 场景 | 触发方式 |
| --- | --- | --- |
| **五阶段旅行规划流水线** | 五项信息 → 资料采集 → 确认草稿 → 设计攻略网页 | `规划杭州 3 日游` |
| **鲜活数据采集与降级** | 官方 API 或联网搜索；未知信息标注未查证 | `查北京酒店和门票价格` |
| **设计驱动的攻略网页生成** | 确认草稿 → 设计参考 → 单文件 HTML + 质检 | `把确认的草稿做成攻略网页` |
| **本地预览与可选分享** | 本地打开双产物；仅按要求部署 | `本地打开；需要时再发布` |

---

### ☁️ 分享与上线
单文件 HTML 无需构建，直接作为 `index.html` 托管到任一静态平台即可，一步获得手机可分享的链接。不强制注册任何平台，本地使用无需账号。

| 平台 | 适用场景 |
| --- | --- |
| GitHub Pages | 已有 GitHub 仓库的用户 |
| 腾讯云开发平台静态托管 | 国内访问快，WorkBuddy / CodeBuddy 用户可一键部署 |
| 阿里云 OSS 静态网站托管 | 已有阿里云账号的用户 |
| Gitee Pages | 已有 Gitee 仓库的国内替代 |

---

### ⚙️ 技术规格
| 项目 | 说明 |
| --- | --- |
| 类型 | 面向国内旅行的 AI 攻略规划 Skill |
| 运行时 | 支持 Skills 与联网搜索的 AI 助手；仅可选路线助手需要 Python 3；无需构建 |
| 输入 | 自然语言需求，含目的地、日期或天数、人数、偏好、出发地 |
| 输出 | Markdown 攻略 + 单文件 HTML 攻略网页；可选静态托管 URL |
| 数据来源 | 美团酒旅官方 API（可选）/ 高德地图 Web 服务 API（可选）/ 联网搜索降级 |

---

### 🛠️ 快速开始
1. **克隆仓库** — 下载 Skill 及设计参考资料。
   ```bash
   git clone https://github.com/muippt/mu-travel-time.git
   ```
2. **安装并验证** — 复制到 Skills 目录，重新加载 AI 助手后检查是否可用。
   ```bash
   mkdir -p ~/.claude/skills
   cp -R mu-travel-time ~/.claude/skills/mu-travel-time
   ```
   ```text
   列出我当前可用的 Skills。
   ```
   可选：`MEITUAN_HT_TOKEN` 增强美团酒旅酒店门票数据；`AMAP_KEY` 增强高德路线距离与用时。
   无凭据自动降级为联网搜索或文字路线说明。
3. **开始规划** — 直接描述旅行，或把已确认的草稿制作成攻略网页。
   ```text
   帮我规划杭州 3 日游。
   把已确认的草稿做成单文件攻略网页并在本地打开。
   ```
   需要线上链接时，说「帮我上线到腾讯云开发平台」即可。

---

### 🔒 安全与隐私
- **本地与私密：**成果保存在工作目录，无分析、追踪或使用数据收集。
- **请求可控：**联网搜索和可选 API 仅接收相关旅行查询，凭据只从环境变量读取。
- **部署可选：**明确要求后才用你自己的账号部署到任一静态托管平台，本地使用无需托管账号。

---

### ⭐ Star 趋势

如果 mu-travel-time 帮你省下了一个做攻略的晚上，欢迎点一个 Star，让更多旅行者看到它。

[![Star History Chart](assets/star-history.png)](https://www.star-history.com/?repos=muippt%2Fmu-travel-time&type=date)

> 一个 Star，就让 AI 旅行攻略规划师被更多旅行者看见。

---

### 👤 作者简介

🎓 清华大学出版社签约作家 / 2026当当影响力作家 / 某互联网大厂 AI 大模型业务 HR 砖家 / 一级人力资源管理师 / 二级心理咨询师 / 野生设计师

📚 著有[《图解团队管理》](https://item.m.jd.com/product/14547345.html)，服务客户有字节跳动、腾讯、百度、中国移动、SMG、BOE…

💡 [微信公众号](https://mp.weixin.qq.com/s/YLtXENt_7WzO2DgJCFUtPA) / [小红书](https://xhslink.com/m/ESxtgUNMdl)：muippt

---

### 📄 许可证与致谢
[MIT](LICENSE) © 2026 木老师 / muippt

- `references/design-systems/` 中的 74 品牌设计令牌源自 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)，同样采用 MIT License；按原格式保留，详见 [NOTICE](NOTICE)。
- 品牌名称与设计令牌分析仅供设计参考。所有品牌名称与商标归各自权利人所有；收录不代表任何隶属关系或官方背书。

> 声明：本项目大部分内容由 AI 辅助完成。如您认为您的作品被使用但未获得适当署名，请提交 issue。
