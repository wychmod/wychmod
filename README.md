<img src="https://capsule-render.vercel.app/api?type=waving&height=170&color=0:0d1117,50:1a7f64,100:2bbc8a&section=header&text=wychmod&fontSize=45&fontColor=ffffff&desc=%E8%A5%BF%E9%83%8A%E6%9C%89%E5%AF%86%E6%9E%97%EF%BC%8C%E5%8A%A9%E5%90%9B%E5%87%BA%E9%87%8D%E5%9B%B4&descSize=17&descAlignY=68&animation=fadeIn" width="100%" />

<div align="center">

# 你好，我是 **wychmod** 👋

**测试开发工程师 / AI 质量工程 · 后端开发 · 北京 · 京东**

*「西郊有密林，助君出重围」—— 用工程化思维保障系统质量，用开源与写作沉淀技术思考。*

<p>
  <img src="https://komarev.com/ghpvc/?username=wychmod&style=flat-square&color=2bbc8a" alt="visitors" />
  <img src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1-tots--and-07C160?style=flat-square&logo=wechat&logoColor=white" alt="wechat" />
  <a href="https://wychmod.github.io"><img src="https://img.shields.io/badge/%E7%9F%A5%E8%AF%86%E5%BA%93-wychmod.github.io-2bbc8a?style=flat-square&logo=github&logoColor=white" alt="blog" /></a>
  <a href="mailto:545480453@qq.com"><img src="https://img.shields.io/badge/Email-545480453%40qq.com-2bbc8a?style=flat-square&logo=gmail&logoColor=white" alt="email" /></a>
</p>

</div>

## 🧭 关于我

- 🔬 **测试开发 / 质量工程**：聚焦自动化测试平台、HTTP 流量录制回放、分布式性能压测与 CI 质量门禁
- 🤖 **AI 测试与 Agent 工程**：探索基于 MBT 的 AI 用例生成、Agent Harness / 沙箱治理与离线评测体系
- ⚙️ **后端工程底座**：具备 Java / Python 后端与中间件自研能力，坚持用研发级标准打造测试工具与基础设施
- 📫 交流合作可通过微信 **tots-and** 或邮件联系

---

## 🧪 质量工程与开源项目矩阵

### 1. 测试开发与质量工程（QA / SDET）

| 项目 | 定位与核心能力 | 技术栈 |
| --- | --- | --- |
| **[test-generator](https://github.com/wychmod/test-generator)** | 🔬 **AI 驱动的测试用例生成 Skill**：基于 MBT 方法论的六阶段流水线，输入需求文档/源代码/API 规范，输出可追溯、可执行的测试用例（适配 26 个 AI 宿主，已发布 npm） | `Python` · `Node.js` · `MBT` · `Agent Skills` |
| **[cloud-meter](https://github.com/wychmod/cloud-meter)** | ⚡ **微服务化云压测引擎平台**：支持 SIMPLE/JMX 双模式压测计划、自定义采样收集器异步投递 Kafka、MinIO 脚本存储与报告服务 | `Java 17` · `Spring Cloud` · `JMeter 5.5` · `Kafka` · `MinIO` |
| **[Request-Record](https://github.com/wychmod/Request-Record)** | 📡 **测开 HTTP 流量录制插件**：实时捕获网页 API 请求、多维度过滤、一键生成 cURL 并导出 JSON/HAR，加速接口自动化用例编写 | `JavaScript` · `Chrome Extension` · `HAR` |

### 2. AI Agent 运行时与工程工具（Agent & Harness）

| 项目 | 定位与核心能力 | 技术栈 |
| --- | --- | --- |
| **[sableos](https://github.com/wychmod/sableos)** | 🛡️ **自托管 Java 原生 Agent OS**：目录化定义 Agent，单 JAR 运行；内置 ReAct 循环、MCP 集成、沙箱审批与全链路审计 | `JDK 21` · `Spring Boot 3` · `MCP` · `SQLite` |
| **[dsh-mini-superagent](https://github.com/wychmod/dsh-mini-superagent)** | 🧩 **多子会话任务编排插件**：主会话派发独立后台子会话并自动回传报告，纯 ESM、零运行时依赖 | `Node.js` · `ESM` · `Agent Orchestration` |
| **[openai-gateway](https://github.com/wychmod/openai-gateway)** | 🔀 **OpenAI 网关微服务**：对接飞书机器人 OAuth 鉴权、多 API Key 筛选转发与 MQ 异步消费存储 | `Python` · `Microservices` · `MQ` |

### 3. 后端底座与核心轮子（Backend & Infrastructure）

| 项目 | 定位与核心能力 | 技术栈 |
| --- | --- | --- |
| **[mini-spring](https://github.com/wychmod/mini-spring)** | 🌱 **手写简易 Spring**：简易版（30 个核心类）与规范版双实现，还原 IoC、AOP、MVC 等核心设计模式 | `Java` · `IoC` · `AOP` · `MVC` |
| **[FlowHub](https://github.com/wychmod/FlowHub)** | 📊 **企业级异步 Excel 导入导出中心**：基于 Outbox + RabbitMQ + Redis + SSE + SXSSF 流式处理的高并发演示架构 | `Spring Boot 3` · `RabbitMQ` · `Redis` · `React 18` |
| **[db-router-springboot-starter](https://github.com/wychmod/db-router-springboot-starter)** | 🗄️ **分库分表路由组件**：支持自定义分库/分表/双字段路由扩展，并通过严格雪崩标准（SAC）散列测试 | `Java` · `Spring Boot Starter` · `MyBatis` |

### 4. 知识沉淀与历史归档

- **[wychmod.github.io](https://wychmod.github.io)** — 个人技术知识库（覆盖计算机基础、后端架构、云原生、**软件测试**、**AI 与 Agent 工程**及在线效率工具箱）
- **[archiving-project](https://github.com/wychmod/archiving-project)** — 历史开源项目归档库与[双语展示站](https://wychmod.github.io/archiving-project/)（通过 `git subtree` 完整保留 `CommitToDo`、`TokenBridge` 等 13 个历史项目的提交历史）

---

## 🛠️ 技术栈

**质量工程与测试**

![JMeter](https://img.shields.io/badge/Perf-JMeter-informational?style=flat&logo=apachejmeter&logoColor=white&color=2bbc8a)
![Pytest](https://img.shields.io/badge/Test-Pytest-informational?style=flat&logo=pytest&logoColor=white&color=2bbc8a)
![Selenium](https://img.shields.io/badge/UI-Selenium-informational?style=flat&logo=selenium&logoColor=white&color=2bbc8a)
![Playwright](https://img.shields.io/badge/E2E-Playwright-informational?style=flat&logo=playwright&logoColor=white&color=2bbc8a)
![RestAssured](https://img.shields.io/badge/API-RestAssured-informational?style=flat&color=2bbc8a)
![MBT](https://img.shields.io/badge/Method-MBT%20%2F%20Eval-informational?style=flat&color=2bbc8a)

**语言与后端框架**

![Java](https://img.shields.io/badge/Code-Java-informational?style=flat&logo=openjdk&logoColor=white&color=2bbc8a)
![Python](https://img.shields.io/badge/Code-Python-informational?style=flat&logo=python&logoColor=white&color=2bbc8a)
![Go](https://img.shields.io/badge/Code-Golang-informational?style=flat&logo=go&logoColor=white&color=2bbc8a)
![JavaScript](https://img.shields.io/badge/Code-JavaScript-informational?style=flat&logo=javascript&logoColor=white&color=2bbc8a)
![Spring Boot](https://img.shields.io/badge/Framework-Spring%20Boot-informational?style=flat&logo=springboot&logoColor=white&color=2bbc8a)
![React](https://img.shields.io/badge/Web-React-informational?style=flat&logo=react&logoColor=white&color=2bbc8a)

**存储、中间件与云原生**

![MySQL](https://img.shields.io/badge/DB-MySQL-informational?style=flat&logo=mysql&logoColor=white&color=2bbc8a)
![Redis](https://img.shields.io/badge/Cache-Redis-informational?style=flat&logo=redis&logoColor=white&color=2bbc8a)
![Kafka](https://img.shields.io/badge/MQ-Kafka-informational?style=flat&logo=apachekafka&logoColor=white&color=2bbc8a)
![RabbitMQ](https://img.shields.io/badge/MQ-RabbitMQ-informational?style=flat&logo=rabbitmq&logoColor=white&color=2bbc8a)
![Docker](https://img.shields.io/badge/Infra-Docker-informational?style=flat&logo=docker&logoColor=white&color=2bbc8a)
![Kubernetes](https://img.shields.io/badge/Infra-Kubernetes-informational?style=flat&logo=kubernetes&logoColor=white&color=2bbc8a)
![Linux](https://img.shields.io/badge/OS-Linux-informational?style=flat&logo=linux&logoColor=white&color=2bbc8a)

---

## 📊 GitHub 数据

<div align="center">

![Followers](https://img.shields.io/github/followers/wychmod?label=Followers&style=flat-square&color=2bbc8a&logo=github&logoColor=white)
![Repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fwychmod&query=%24.public_repos&label=%E5%85%AC%E5%BC%80%E4%BB%93%E5%BA%93&style=flat-square&color=2bbc8a&logo=github&logoColor=white)
![openai-gateway stars](https://img.shields.io/github/stars/wychmod/openai-gateway?label=openai--gateway&style=flat-square&color=2bbc8a&logo=github&logoColor=white)
![mini-spring stars](https://img.shields.io/github/stars/wychmod/mini-spring?label=mini--spring&style=flat-square&color=2bbc8a&logo=github&logoColor=white)
![test-generator stars](https://img.shields.io/github/stars/wychmod/test-generator?label=test--generator&style=flat-square&color=2bbc8a&logo=github&logoColor=white)

[![Readme Quotes](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=dark)](https://github.com/piyushsuthar/github-readme-quotes)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:2bbc8a,50:1a7f64,100:0d1117&section=footer" width="100%" />
