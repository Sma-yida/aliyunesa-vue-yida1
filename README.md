# 边缘智能工具集 - ESA Edge Toolbox

![ESA Logo](./public/ESA.png)

> 本项目由阿里云ESA提供加速、计算和保护

## 项目简介

边缘智能工具集是一个基于阿里云边缘安全加速（ESA）平台构建的综合性Web应用工具集合。本项目充分利用了ESA的边缘计算能力，为用户提供了一系列实用、高效的开发工具，包括边缘节点检测、JSON格式化、Markdown编辑器、文本编码解码、存储管理和性能监控等功能。

### 项目特色

- ⚡ **边缘加速**: 基于阿里云ESA边缘节点，全球用户享受低延迟访问体验
- 🌐 **实时检测**: 边缘节点信息检测，实时展示网络性能和节点信息
- 🛠️ **实用工具**: 集成6大实用工具，满足日常开发需求
- 💻 **现代化UI**: 采用Vue 3 + TypeScript构建，界面美观、交互流畅
- 📦 **边缘存储**: 支持本地存储管理，结合边缘存储能力
- ⚡ **性能监控**: 实时监控FPS、内存、网络等性能指标

## 功能模块

### 1. 🌐 边缘节点检测
- 实时检测客户端IP和地理位置
- 网络延迟测试
- 边缘加速服务状态显示
- 边缘节点信息展示

### 2. 📋 JSON格式化工具
- JSON格式化和美化
- JSON压缩和验证
- 自定义缩进（2/4/8空格）
- 一键复制功能
- 语法错误提示

### 3. ✍️ Markdown编辑器
- 实时Markdown编辑和预览
- 语法高亮显示
- 支持表格、代码块、链接等
- 本地存储功能
- HTML导出功能

### 4. 🔐 文本编码解码工具
- Base64编码/解码
- URL编码/解码
- Unicode编码/解码
- Hex（十六进制）编码/解码
- HTML实体编码/解码

### 5. 💾 存储管理
- LocalStorage管理
- SessionStorage管理
- Cookies查看
- 存储数据编辑和删除
- 数据导出功能

### 6. ⚡ 性能监控
- 实时FPS监控
- 内存使用情况
- 网络类型和速度
- 页面加载时间统计
- First Paint/FCP指标
- 性能优化建议

## 技术栈

- **前端框架**: Vue 3 (Composition API)
- **开发语言**: TypeScript
- **构建工具**: Vite 7
- **边缘平台**: 阿里云ESA (Edge Security Accelerator)
- **部署方式**: ESA Pages

## 技术实现亮点

### 1. 边缘计算应用
- **边缘部署**: 项目部署在ESA Pages上，利用边缘节点就近提供服务，大幅降低延迟
- **边缘缓存**: 静态资源通过边缘缓存加速，提升访问速度
- **边缘函数**: 可扩展使用边缘函数处理请求，减少服务器压力
- **边缘存储**: 结合边缘存储能力，实现数据的快速读写

### 2. 现代化前端技术
- **Vue 3 Composition API**: 使用最新的Composition API，代码结构清晰、可维护性强
- **TypeScript**: 全面的类型支持，提升代码质量和开发体验
- **响应式设计**: 适配各种屏幕尺寸，移动端和桌面端都有良好体验
- **性能优化**: 组件懒加载、代码分割等优化策略

### 3. 实用性设计
- **即用即走**: 无需安装，打开即用
- **本地存储**: 支持数据持久化，方便用户使用
- **实时反馈**: 所有操作都有即时反馈，用户体验友好
- **错误处理**: 完善的错误提示和处理机制

## 项目价值

### 实用性
- **开发者工具集**: 集成了开发中常用的JSON格式化、Markdown编辑、编码解码等工具，提高开发效率
- **性能监控**: 帮助开发者实时了解应用性能状况，快速定位问题
- **存储管理**: 方便管理和调试本地存储数据

### 创意性
- **边缘应用创新**: 充分利用边缘计算的优势，将传统Web工具与边缘技术结合
- **一体化设计**: 将多个实用工具整合在一个平台上，避免频繁切换工具
- **可视化展示**: 通过图表和实时数据展示，让用户直观了解边缘计算的优势

### 技术深度
- **全栈边缘应用**: 完整使用了ESA的边缘生态产品（Pages + 边缘函数 + 边缘存储 + 缓存）
- **性能优化**: 通过边缘节点部署，实现低延迟、高可用的服务
- **实时监控**: 实现了完整的性能监控系统，包括FPS、内存、网络等指标
- **现代化架构**: 采用最新的Vue 3和TypeScript技术栈，代码质量高

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## 部署说明

本项目部署在阿里云ESA Pages上，通过以下步骤完成部署：

1. 将代码推送到GitHub仓库
2. 在ESA Pages中关联GitHub仓库
3. 配置构建命令和输出目录
4. 自动部署和发布

详细的部署步骤请参考：[将Github项目部署至Pages](https://help.aliyun.com/document_detail/xxx.html)

## 项目结构

```
vite-vue-yida/
├── src/
│   ├── components/          # 组件目录
│   │   ├── EdgeInfo.vue    # 边缘节点检测
│   │   ├── JsonFormatter.vue # JSON格式化
│   │   ├── MarkdownEditor.vue # Markdown编辑器
│   │   ├── TextEncoder.vue   # 编码解码工具
│   │   ├── StorageManager.vue # 存储管理
│   │   └── PerformanceMonitor.vue # 性能监控
│   ├── App.vue             # 主应用组件
│   ├── main.ts             # 入口文件
│   └── style.css           # 全局样式
├── public/                 # 静态资源
├── index.html              # HTML模板
├── vite.config.ts          # Vite配置
└── package.json            # 项目配置
```

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge

## 许可证

MIT License

## 作者

ESA开发者

## 相关链接

- [阿里云ESA官网](https://www.aliyun.com/product/esa)
- [ESA文档](https://help.aliyun.com/product/xxx.html)
- [Vue 3文档](https://vuejs.org/)
- [Vite文档](https://vite.dev/)

---

**声明**: 本项目由阿里云ESA提供加速、计算和保护

![ESA](./public/ESA.png)
