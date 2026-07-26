# ⚡ 资金费率年化计算器 | Crypto Funding Rate Calculator

一款极简、高颜值的加密货币永续合约资金费率年化计算器，支持**单利 (APR)** 与 **复利 (APY)** 实时测算，适配币安 (Binance)、OKX、Bybit 等主流交易所。

> 🌐 **在线访问地址 (Live Demo)**：  
> 👉 **[https://pengjinlong.github.io/funding-rate-calculator/](https://pengjinlong.github.io/funding-rate-calculator/)** *(点击直接跳转访问)*

---

## ✨ 核心功能

* ⚡ **零依赖秒开**：100% 本地原生 HTML5 + CSS3 + Vanilla JS 构建，无任何第三方网络资源依赖，0 秒加载。
* 🌐 **中/英双语无缝切换**：支持中文 (Chinese) 与 English 实时一键切换。
* 📈 **单利与复利双视角**：
  * **单利年化 (APR)**：未考虑利息复投的直观年化。
  * **复利年化 (APY)**：按每期收付利息自动复投计算的综合年化。
* ⏱️ **灵活结算周期**：预设 1小时、2小时、4小时、8小时 等常用周期，并支持自定义小数输入。
* 💰 **收益/支出金额测算**：输入拟持仓 USDT 本金，实时计算每日及每年的预计收付利息。
* 🎨 **暗黑玻璃拟态美学**：采用现代 Glassmorphic 深色视觉风格，自带正负费率高亮与氛围光特效。
* 📱 **全终端自适应**：完美适配 PC 桌面端与 iPhone/Android 移动端屏幕，列宽恒定防塌陷。
* 🔍 **SEO 深度优化**：内置 Open Graph 社交分享卡片、Schema.org 结构化数据及 FAQ 常见问题解析。

---

## 🚀 使用方法

### 1. 在线使用
直接点击访问：[https://pengjinlong.github.io/funding-rate-calculator/](https://pengjinlong.github.io/funding-rate-calculator/)

### 2. 本地直接打开
克隆仓库或直接下载 `index.html` 文件，双击即可在任何浏览器中运行：
```bash
git clone https://github.com/pengjinlong/funding-rate-calculator.git
cd funding-rate-calculator
# 双击 index.html 即可使用
```

---

## 📐 计算公式说明

* **每日结算频次**：
  $$\text{Times per Day} = \frac{24}{\text{结算间隔(小时)}}$$

* **单利年化收益率 (APR)**：
  $$\text{APR} = \text{单次资金费率} \times \left( \frac{24}{\text{结算间隔(小时)}} \right) \times 365$$

* **复利年化收益率 (APY)**：
  $$\text{APY} = \left( 1 + \text{单次资金费率} \right)^{\left( 365 \times \frac{24}{\text{结算间隔(小时)}} \right)} - 1$$

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 协议开源。
