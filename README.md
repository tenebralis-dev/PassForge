# 🔐 PassForge

**密码学安全的离线密码生成器** — 单文件、零依赖、无需安装。

### 👉 [在线体验 Live Demo](https://tenebralis-dev.github.io/PassForge/)

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
  <img src="https://img.shields.io/badge/Zero-Dependencies-green.svg" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/100%25-Offline-orange.svg" alt="100% Offline">
</p>

## ✨ 特性

- 🛡️ **密码学安全** — 使用 Web Crypto API (`crypto.getRandomValues`) 生成真随机数
- 🎯 **消除 Modulo Bias** — 基于 rejection sampling 确保每个字符被均匀选取
- 🔀 **Fisher-Yates 安全洗牌** — 保证密码字符排列的密码学随机性
- 📊 **实时强度评估** — 基于信息熵（bit entropy）计算密码强度
- 🔌 **完全离线** — 单个 HTML 文件，无需网络、无需后端、无数据外传
- 🎨 **精美 UI** — 暗色玻璃拟态设计，流畅动画，响应式布局

## 🚀 使用方法

**方式一：直接打开**

下载 `index.html`，用浏览器直接打开即可使用。

**方式二：Clone 仓库**

```bash
git clone https://github.com/tenebralis-dev/PassForge.git
cd PassForge
# 用浏览器打开 index.html
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

## 🔧 可配置选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| 密码长度 | 4 – 64 字符 | 16 |
| 大写字母 | A – Z | ✅ 开启 |
| 小写字母 | a – z | ✅ 开启 |
| 数字 | 0 – 9 | ✅ 开启 |
| 特殊符号 | `!@#$%^&*()_+-=[]{}\|;:,.<>?` | ✅ 开启 |

## 🛡️ 安全原理

### 1. CSPRNG（密码学安全伪随机数生成器）
使用浏览器原生 `crypto.getRandomValues()` 而非 `Math.random()`，确保生成的随机数不可预测。

### 2. Rejection Sampling（拒绝采样）
通过丢弃不在有效范围内的随机数，完全消除 modulo bias，保证字符池中每个字符被选中的概率完全相等。

### 3. 约束满足 + 安全洗牌
先从每个启用的字符类别中各取一个字符（确保覆盖），再用剩余位置随机填充，最后使用 Fisher-Yates 洗牌算法打乱顺序，防止可预测的字符位置模式。

## 📄 License

[MIT](./LICENSE) © tenebralis-dev
