# Project Context

## Purpose
JinniAI 是一款 AI 超级个人助理产品，旨在帮助用户在工作与生活中处理沟通、文档、学习、任务管理、消费决策、出行安排等大量琐碎事务。系统将从用户的需求与痛点出发，实现从信息整理、文档处理、任务执行，到点外卖、买票、购物、行程规划等生活事务在内的全流程智能协作。

### 核心目标
- 代替用户处理重复性、繁杂的事务操作
- 理解用户需求并主动协助生活
- 实现真正的"只需表达需求，其他交给 AI 处理"的智能体验
- 覆盖工作、学习、生活的全领域数字伴随者

## Tech Stack
- **前端框架**: React / Vue / Svelte (Web), React Native / Flutter (移动端), Electron (桌面端)
- **后端框架**: Node.js / FastAPI / Express / NestJS
- **数据库**: PostgreSQL / MySQL / MongoDB + Redis (缓存)
- **向量搜索**: FAISS / Chroma / Milvus
- **AI模型**: GLM API (文本生成、问答、Vision)
- **OCR/图像处理**: Tesseract / PaddleOCR / GLM Vision API
- **自动化框架**: Celery / Bull / RabbitMQ
- **安全**: HTTPS/TLS, AES-256 加密, OAuth2 / JWT 认证
- **支付集成**: 支付宝、微信支付、Apple Pay
- **第三方API**: 美团、饿了么、携程、去哪儿、Google Calendar、Outlook Calendar

## Project Conventions

### Code Style
- 使用 TypeScript 作为主要开发语言（前端和后端）
- 采用 ESLint + Prettier 进行代码格式化
- 函数命名使用 camelCase，文件命名使用 kebab-case
- 组件命名使用 PascalCase
- 常量使用 UPPER_SNAKE_CASE
- 遵循 RESTful API 设计原则
- 使用语义化的 Git commit messages

### Architecture Patterns
- **微服务架构**: 核心功能模块化，便于独立部署和扩展
- **事件驱动**: 使用消息队列处理异步任务
- **API优先**: 前后端通过标准 REST API 通信
- **响应式设计**: 支持多端适配和跨端同步
- **数据安全**: 敏感数据加密存储，去敏化支付处理

### Testing Strategy
- **单元测试**: 覆盖核心业务逻辑和工具函数
- **集成测试**: 验证API接口和数据库操作
- **端到端测试**: 测试完整的用户操作流程
- **性能测试**: 确保检索和生成速度在合理范围内
- **安全测试**: 验证支付安全和数据保护机制

### Git Workflow
- **主分支**: main (生产环境)
- **开发分支**: develop (开发环境)
- **功能分支**: feature/功能名称
- **修复分支**: hotfix/问题描述
- **发布分支**: release/版本号
- 使用 Pull Request 进行代码审查
- 自动化 CI/CD 流水线

## Domain Context
- **用户语气风格个性化**: 分析用户上传文档，提取写作风格特征
- **文件/知识库检索**: 基于向量搜索的语义检索
- **自动化任务执行**: 邮件发送、日程管理、下单等
- **去敏化支付**: AI生成订单，用户完成支付
- **跨端同步**: 数据和任务状态在多设备间同步
- **智能提醒**: 基于AI的个性化提醒和通知

## Important Constraints
- **支付安全**: AI不直接处理用户支付信息，只生成订单内容
- **数据隐私**: 敏感用户数据加密存储，细粒度权限控制
- **性能要求**: 检索响应时间 < 2秒，文本生成时间 < 5秒
- **可用性**: 支持Web、移动端、桌面端多端访问
- **扩展性**: 支持接入新的第三方服务和API
- **合规性**: 遵守相关数据保护法规和支付行业标准

## External Dependencies
- **GLM AI服务**: 智能对话、文本生成、图像分析
- **支付平台**: 支付宝、微信支付、Apple Pay API
- **生活服务**: 美团、饿了么、携程、去哪儿、淘宝、京东API
- **办公集成**: Google Calendar、Outlook Calendar、Gmail API
- **云服务**: AWS/阿里云/腾讯云 (存储、计算、数据库)
- **监控告警**: 系统监控、日志收集、性能分析
