# 文脉 Guardian

## 智能文化遗产保护平台

文脉 Guardian 是一个面向文化遗产保护场景的智能管理系统，围绕“文物展示、参观预约、文物收藏、专家修缮、环境监测和知识问答”构建一体化平台。

项目将移动端应用、后端服务、物联网硬件、数据可视化、检索增强生成（RAG）和 AI 预测分析结合起来，为普通用户、文物保护专家和管理人员提供不同的使用入口。

[项目展示](#项目展示) · [核心功能](#核心功能) · [技术栈](#技术栈) · [项目资料下载](https://pan.quark.cn/s/58af01f17e86)

## 项目展示

界面采用暖棕与米白配色，结合传统文化元素呈现文物信息。以下截图均提取自项目汇报 PPT，点击图片可查看大图。

### 文物浏览与保护记录

<table>
  <tr>
    <th width="33%">重华阁 · 文物展览</th>
    <th width="33%">文物详情</th>
    <th width="33%">修契录 · 保护记录</th>
  </tr>
  <tr>
    <td align="center"><a href="./assets/cultural-heritage/artifact-gallery.png"><img src="./assets/cultural-heritage/artifact-gallery.png" alt="重华阁文物展览页面，包含分类导航和文物卡片" width="250"></a></td>
    <td align="center"><a href="./assets/cultural-heritage/artifact-detail.png"><img src="./assets/cultural-heritage/artifact-detail.png" alt="文物详情页面，展示文物图片、介绍与基本信息" width="250"></a></td>
    <td align="center"><a href="./assets/cultural-heritage/conservation-records.png"><img src="./assets/cultural-heritage/conservation-records.png" alt="修契录页面，展示环境监测指标和文物保护记录" width="250"></a></td>
  </tr>
</table>

### 公众服务与专家工作台

<table>
  <tr>
    <th width="33%">留香约 · 参观预约</th>
    <th width="33%">吾心斋 · 用户中心</th>
    <th width="33%">专家工作台</th>
  </tr>
  <tr>
    <td align="center"><a href="./assets/cultural-heritage/visit-booking.png"><img src="./assets/cultural-heritage/visit-booking.png" alt="留香约参观预约页面" width="250"></a></td>
    <td align="center"><a href="./assets/cultural-heritage/user-center.png"><img src="./assets/cultural-heritage/user-center.png" alt="吾心斋用户中心，展示个人信息与常用功能入口" width="250"></a></td>
    <td align="center"><a href="./assets/cultural-heritage/expert-workbench.png"><img src="./assets/cultural-heritage/expert-workbench.png" alt="专家工作台中的文物保护工作信息" width="250"></a></td>
  </tr>
</table>

### 专家信息与环境控制

<table>
  <tr>
    <th width="50%">专家个人中心</th>
    <th width="50%">环境监测与控制</th>
  </tr>
  <tr>
    <td align="center"><a href="./assets/cultural-heritage/expert-profile.png"><img src="./assets/cultural-heritage/expert-profile.png" alt="专家个人中心，展示专家资料与负责的文物" width="290"></a></td>
    <td align="center"><a href="./assets/cultural-heritage/environment-control.png"><img src="./assets/cultural-heritage/environment-control.png" alt="环境控制界面，展示温湿度、光照等环境指标与控制入口" width="290"></a></td>
  </tr>
</table>

### RAG 知识问答

结合文化遗产保护知识库检索结果生成回答，提供面向专业资料的问答入口。

![文化遗产保护 RAG 智能问答界面](./assets/cultural-heritage/rag-question-answer.png)

<details>
  <summary>查看文档搜索界面</summary>

  <p align="center">
    <img src="./assets/cultural-heritage/document-search.png" alt="知识库文档搜索界面及检索结果" width="720">
  </p>
</details>

### AI 环境趋势预测

通过图表展示温度、湿度、光照和气体浓度等指标的预测结果。

![环境指标趋势预测图表](./assets/cultural-heritage/environment-prediction.png)

<details>
  <summary>查看数据分析报告示例</summary>

  <p align="center">
    <img src="./assets/cultural-heritage/analysis-report.png" alt="环境监测数据分析报告示例" width="800">
  </p>
</details>

## 项目背景

传统文物保护工作通常依赖人工巡检和分散记录，存在环境数据无法实时获取、修缮信息难以长期追踪、专业知识利用效率不高等问题。

本项目通过温湿度、光照等传感器持续采集文物保存环境数据，并将数据传输到管理平台；同时提供文物信息展示、修缮记录管理、专家协作、知识库检索和智能问答等功能，辅助文物保护工作的数字化管理。

## 核心功能

### 普通用户端

- 文物展览：展示文物图片、分类信息和详细介绍，支持分类筛选与搜索。
- 文物收藏：收藏或取消收藏感兴趣的文物。
- 参观预约：选择预约时间，填写联系电话、参观人数和备注，并查看或取消预约记录。
- 个人中心：查看个人信息、收藏记录和预约记录。
- 天气信息：将预约记录与和风天气 API 返回的天气信息关联展示。

### 专家工作台

- 专家身份认证与登录后跳转。
- 查看负责文物的基本信息和当前修复状态。
- 上传、查看和维护文物保护修缮记录。
- 查看专家个人信息及参与的文物保护工作记录。
- 查看环境监测数据和系统动态。

### 环境监测与控制

- 实时采集温度、湿度和光照强度等环境数据。
- 通过 OLED 屏幕显示传感器数据和系统状态。
- 根据环境条件触发不同颜色的警示灯。
- 通过 Wi-Fi 接入网络，使用 MQTT 与后端进行双向通信。
- 后端可向硬件发送 JSON 格式的控制指令，例如提示信息和显示刷新配置。

### RAG 知识库与智能问答

- 文档导入、切分与向量化。
- 知识库内容查看与文档搜索。
- 基于检索结果的文化遗产保护知识问答。
- 使用 DeepSeek API 提供大模型能力。

### AI 预测分析与数据可视化

- 使用 ARIMA、LSTM 和随机森林等模型进行环境趋势预测。
- 生成环境数据分析结果。
- 使用 Matplotlib 展示监测数据和预测结果。
- 使用 DataEase 构建数据可视化大屏。

## 系统架构

```text
普通用户端 / 专家工作台
            │
            │ RESTful API / WebSocket
            ▼
       Spring Boot 后端 ───── MySQL
            │
            ├── 文物、用户、预约、收藏与修缮记录
            ├── MQTT 服务 ─── 环境监测硬件
            ├── RAG 服务 ─── FAISS 向量库 ─── DeepSeek
            └── AI 预测分析 ─── 数据可视化
```

## 技术栈

| 模块 | 技术 |
| --- | --- |
| 移动端前端 | uni-app、Vue 3、JavaScript、CSS/SCSS、GSAP |
| 后端服务 | Spring Boot、Spring Web、Spring Security、Spring Data JPA、Hibernate |
| 数据库 | MySQL |
| 实时通信 | MQTT、WebSocket |
| 硬件端 | OpenHarmony、温湿度传感器、光照传感器、OLED、警示灯、Wi-Fi 模块 |
| RAG 服务 | FastAPI、LangChain、FAISS、RecursiveCharacterTextSplitter、sentence-transformers/all-MiniLM-L6-v2 |
| AI 与数据分析 | DeepSeek、Pandas、SQLAlchemy、StatsModels、TensorFlow、scikit-learn |
| 可视化 | Matplotlib、DataEase、Gradio |

## 项目迭代

- 第一阶段：完成普通用户端、专家端、文物信息展示、收藏、预约、环境监测和基础修缮记录功能。
- 第二阶段：加入 RAG 文档处理、知识库查看、文档搜索和智能问答功能。
- 第三阶段：加入 AI 自学习预测分析、环境趋势预测、数据分析可视化、OLED 实时显示和天气预报 API。

## 项目亮点

- 将文物展示、公众服务和专家保护工作放在同一个平台中。
- 通过传感器和 MQTT 实现文物保存环境的实时监测。
- 通过 RAG 将文化遗产保护资料转化为可检索、可问答的知识库。
- 将历史记录、实时数据和预测结果结合，为后续保护决策提供数据支持。
- 采用水墨风格和传统文化元素进行界面设计，体现文化遗产主题。

## 项目资料

完整项目源码、演示材料及相关文件可通过夸克网盘获取：

[下载“文物管理系统”项目资料](https://pan.quark.cn/s/58af01f17e86)

也可以复制以下链接，在夸克网盘 APP 中打开：

```text
https://pan.quark.cn/s/58af01f17e86
```
