

# SmartPhone Benchmark Compare ✨
> 一个面向智能终端性能分析的可视化对比平台，基于官方规格数据构建，实现旗舰手机硬件参数、性能指标与综合表现的多维度对比。
<p align="center">
  <a href="https://github.com/Aventardo7777/SmartPhone-Benchmark-Compare/stargazers">
    <img src="https://img.shields.io/github/stars/Aventardo7777/SmartPhone-Benchmark-Compare?style=for-the-badge&logo=github&color=yellow" alt="Stars">
  </a>
  <a href="https://github.com/Aventardo7777/SmartPhone-Benchmark-Compare/network/members">
    <img src="https://img.shields.io/github/forks/Aventardo7777/SmartPhone-Benchmark-Compare?style=for-the-badge&logo=github&color=blue" alt="Forks">
  </a>
  <a href="https://github.com/Aventardo7777/SmartPhone-Benchmark-Compare/issues">
    <img src="https://img.shields.io/github/issues/Aventardo7777/SmartPhone-Benchmark-Compare?style=for-the-badge&logo=github&color=red" alt="Issues">
  </a>
  <a href="https://github.com/Aventardo7777/SmartPhone-Benchmark-Compare/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/Aventardo7777/SmartPhone-Benchmark-Compare?style=for-the-badge&color=green" alt="License">
  </a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON">
</p>

## ✨ Demo 线上演示
<p align="center">
  <a href="https://aventardo7777.github.io/SmartPhone-Benchmark-Compare/">
    <img src="https://img.shields.io/badge/GitHub%20Pages-Live%20Demo-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Pages Demo">
  </a>
</p>
<p align="center">
  <!-- 请替换为你的实际截图或 GIF 动图路径 -->
 <img width="2089" height="1318" alt="image" src="https://github.com/user-attachments/assets/940407d7-4ab5-4d97-93ef-c5863177ee05" />
</p>

## 📖 目录
- [SmartPhone Benchmark Compare ✨](#smartphone-benchmark-compare-)
- [Demo 线上演示](#-demo-线上演示)
- [项目简介](#-项目简介)
- [功能特性](#-功能特性)
- [技术栈](#-技术栈)
- [快速开始](#-快速开始)
- [数据结构说明](#-数据结构说明)
- [界面与交互设计](#-界面与交互设计)
- [架构概览](#-架构概览)
- [部署与 GitHub Pages](#-部署与-github-pages)
- [二次开发与扩展](#-二次开发与扩展)
- [贡献指南](#-贡献指南)
- [许可证](#-许可证)
- [致谢与参考](#-致谢与参考)

## 📝 项目简介
**SmartPhone Benchmark Compare** 是一个面向智能终端性能分析的可视化对比平台，基于官方规格数据构建，实现旗舰手机硬件参数、性能指标与综合表现的多维度对比。
用户可以在浏览器中：
- 左右双栏选择两款旗舰手机
- 实时对比 CPU / GPU / 屏幕、存储、电池等核心参数
- 通过可视化图表快速识别性能差异
- 响应式设计，支持桌面与移动端访问
项目完全基于 **HTML5 / CSS3 / JavaScript**，数据以 **JSON** 格式维护，无后端依赖，可直接通过 GitHub Pages 部署为纯静态站点。

## 🚀 功能特性
### 1. 双手机实时对比
- 支持从预置手机列表中选择两款设备进行“左右对比”视图
- 自动对齐相同参数维度，高亮差异项，直观展示优劣
### 2. 官方规格整理数据库
- 数据来源于官方公开规格，整理为结构化 JSON
- `data/phones.json` 集中管理所有手机参数，便于维护与扩展
### 3. 响应式 UI 设计
- 采用 Flexbox / Grid 布局，适配不同屏幕尺寸
- 支持深色 / 浅色主题切换（如已实现，可强调）
- 移动端友好的交互与布局
### 4. GitHub Pages 一键部署
- 无需服务器，推送到 GitHub 后自动构建与发布
- 支持自定义域名（可选）
### 5. 易于扩展
- 纯静态架构，方便添加新手机型号、新参数维度
- 可集成第三方图表库（如 Chart.js / ECharts 等，按需添加）

## 🛠 技术栈
| 类别 | 技术 |
|------|------|
| 前端语言 | HTML5, CSS3, JavaScript |
| 数据格式 | JSON |
| 部署方式 | GitHub Pages（静态站点） |
| 版本控制 | Git / GitHub |
---
## 🏁 快速开始
### 在线访问（推荐）
点击顶部 **Demo** 按钮，或访问：
`https://aventardo7777.github.io/SmartPhone-Benchmark-Compare/`
### 本地运行
```bash
# 1. 克隆仓库
git clone https://github.com/Aventardo7777/SmartPhone-Benchmark-Compare.git
# 2. 进入项目目录
cd SmartPhone-Benchmark-Compare
# 3. 使用任意静态服务器打开 index.html
# 示例：使用 Python 内置服务器
python -m http.server 8080
# 或使用 Node.js 的 http-server（需先安装）
npx http-server -p 8080
```
然后在浏览器打开：
`http://localhost:8080`

## 📊 数据结构说明
手机数据统一存储在 `data/phones.json`，项目通过 JavaScript 加载并渲染到 UI 中。
### JSON 结构示意（请根据实际字段微调）
```json
[
  {
    "id": "samsung-galaxy-s26-ultra",
    "brand": "Samsung",
    "model": "Galaxy S26 Ultra",
    "platform": "Android",
    "chipset": "Exynos 2600 / Snapdragon 8 Elite Gen5（按地区）",
    "cpu": {
      "cores": 10,
      "architecture": "Deca-core",
      "maxFreqGHz": 3.8
    },
    "gpu": {
      "model": "Xclipse 960 / Adreno 840",
      "benchmarkScore": 7200
    },
    "display": {
      "sizeInch": 6.9,
      "resolution": "3200×1440",
      "refreshRateHz": 120,
      "type": "Dynamic AMOLED 2X"
    },
    "memory": {
      "ramGB": 12,
      "storageGB": 256,
      "storageType": "UFS 5.0"
    },
    "battery": {
      "capacityMah": 5000,
      "fastChargeW": 65,
      "wirelessCharge": true
    },
    "releaseYear": 2026
  }
]
```
> 提示：你可以按实际字段调整上述示例，例如增加 `antutuScore`、`geekbenchScore` 等跑分维度。

## 🎨 界面与交互设计
### 主页面布局
- 顶部：项目标题 + 主题切换 / 布局控制按钮
- 中部：
  - 左侧手机选择区 + 详细规格面板
  - 右侧手机选择区 + 详细规格面板
  - 中央对比区域：高亮差异项，使用进度条或雷达图展示综合评分
- 底部：版权信息与项目链接
### 交互特效（建议实现）
- 滚动进入视图时，卡片使用 `IntersectionObserver` 触发淡入 + 上移动画
- 切换手机时，参数变化以平滑过渡或闪烁高亮
- 按钮使用微妙的阴影与缩放反馈（`:active` / `:hover`）
示例 CSS（淡入上移动画）：
```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.card {
  animation: fadeInUp 0.6s ease-out both;
}
```

## 🏗 架构概览
```mermaid
flowchart LR
  A[用户浏览器] --> B[index.html]
  B --> C[JS 主逻辑<br/>main.js]
  C --> D[phones.json<br/>数据层]
  C --> E[DOM 渲染<br/>对比 UI]
  C --> F[可选：图表库<br/>Chart.js/ECharts]
  B --> G[样式<br/>CSS + 主题]
  D --> C
```

## 🚢 部署与 GitHub Pages
1. 将代码推送到 `main` 分支；
2. 在仓库 **Settings → Pages** 中，选择：
   - Source：`main` 分支，`/ (root)` 目录；
3. 等待几分钟，访问：
`https://aventardo7777.github.io/SmartPhone-Benchmark-Compare/`

## 🔧 二次开发与扩展
### 添加新手机型号
编辑 `data/phones.json`，追加新的 JSON 对象，确保字段与现有结构保持一致。
### 增加新参数维度
- 在 JSON 中添加新字段，例如 `cameraScore`、`priceRegion`；
- 更新 JS 逻辑，将新字段渲染到对比 UI 中；
- 可选：在图表组件中新增维度。
### 集成可视化图表
示例：使用 Chart.js 绘制雷达图：
```html
<canvas id="radarChart" width="400" height="400"></canvas>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script>
  const ctx = document.getElementById('radarChart');
  const radarChart = new Chart(ctx, {
    type: 'radar',
    data: {
      labels: ['CPU', 'GPU', 'RAM', 'Storage', 'Battery'],
      datasets: [
        {
          label: 'Galaxy S26 Ultra',
          data: [9, 8.5, 9, 8, 7.5],
          backgroundColor: 'rgba(54, 162, 235, 0.2)'
        },
        {
          label: 'iPhone 15 Pro Max',
          data: [8.8, 9, 8, 9, 7],
          backgroundColor: 'rgba(255, 99, 132, 0.2)'
        }
      ]
    }
  });
</script>
```

## 🤝 贡献指南
欢迎提交 Issue 与 Pull Request：
- Fork 本仓库；
- 新建分支：`git checkout -b feature/awesome-feature`；
- 提交改动：`git commit -m 'Add awesome feature'`；
- 推送分支：`git push origin feature/awesome-feature`；
- 创建 Pull Request，并描述改动内容与测试情况。
---
## 📄 许可证
本项目采用 MIT 许可证，详见 LICENSE 文件。

## 🙏 致谢与参考
- 感谢所有公开手机规格与评测数据的平台与社区；
- 灵感来源：各类手机对比网站与可视化项目。
