# 项目分析报告 (Ifoodme Analysis)

本项目是一个基于前后端分离架构的点餐系统，包含两个主要的子目录，分别对应前端和后端工程。以下是详细的分析报告：

## 1. 目录结构概览

*   **`online-order-vue`**: 前端项目目录
*   **`yshop-drink`**: 后端项目目录

## 2. 后端项目分析 (`yshop-drink`)

这是一个基于 Java 的多模块 Maven 项目，主要用于提供点餐系统的 API 服务。

### 核心技术栈 (Tech Stack)
*   **语言**: Java 17
*   **框架**: Spring Boot 3.2.2
*   **构建工具**: Maven (使用了 `flatten-maven-plugin` 进行版本管理)
*   **ORM/数据库**: Mybatis Plus (推测, 基于常见组合), Redis
*   **安全认证**: Spring Security, OAuth2, JWT
*   **其他工具**: Lombok, MapStruct

### 模块结构 (Modules)
项目采用了模块化设计，主要模块包括：
*   **`yshop-server`**: 主启动模块 (Server)
*   **`yshop-framework`**: 核心框架组件
*   **`yshop-dependencies`**: 统一依赖管理
*   **业务模块**:
    *   `yshop-module-system`: 系统管理模块
    *   `yshop-module-mall`: 商城核心模块
    *   `yshop-module-pay`: 支付模块
    *   `yshop-module-mp`: 微信公众号/小程序模块
    *   `yshop-module-member`: 会员模块
    *   `yshop-module-marketing`: 营销模块 (优惠券、积分等)
    *   `yshop-module-infra`: 基础设施模块

### 主要功能
根据原 README 描述，该系统支持多门店模式，包含店铺管理、积分兑换、云小票打印、订单管理、多规格 SKU 等功能，并支持微信小程序和 H5 端。

---

## 3. 前端项目分析 (`online-order-vue`)

这是一个基于 Vue 3 的现代前端应用，负责点餐系统的用户界面和交互。

### 核心技术栈 (Tech Stack)
*   **框架**: Vue 3.4
*   **构建工具**: Vite 5.1
*   **语言**: TypeScript 5.3
*   **UI 组件库**: Element Plus 2.6
*   **状态管理**: Pinia (配合 `pinia-plugin-persistedstate` 做持久化)
*   **路由**: Vue Router 4
*   **HTTP 客户端**: Axios
*   **CSS 工具**: UnoCSS, SCSS, PostCSS

### 关键依赖与特性
*   **图表**: ECharts 5.5
*   **表单生成**: `@form-create/element-ui`
*   **富文本编辑器**: WangEditor
*   **音视频**: Video.js, Benz AMR Recorder
*   **流程图**: BPMN.js (用于工作流展示)
*   **测试**: Playwright (E2E 测试)
*   **代码规范**: ESLint, Prettier, Stylelint, Commitlint

## 4. 总结

该项目是一个功能完善的企业级点餐系统解决方案。
*   **后端** 采用了最新的 Spring Boot 3 + Java 17 技术栈，架构清晰，模块化程度高，易于扩展。
*   **前端** 使用了 Vue 3 + Vite + TypeScript 的主流且高性能的技术组合，集成了丰富的组件库和工具，开发体验良好。
