# 开发者工具箱 (Developer Tools Collection)

一站式开发工具集合，提供各种实用的在线工具，帮助开发者提高工作效率。

## 🌟 功能特性

- **30+ 实用工具**: 涵盖编码、转换、加密、测试等多个领域
- **现代化界面**: 使用 Tailwind CSS 构建的响应式设计
- **离线可用**: 大部分工具支持离线使用
- **开源免费**: 完全开源，可自由使用和修改

## 🛠️ 工具列表

### 编码/解码工具
- **Base64 编码解码** - Base64 格式转换工具
- **URL 编码解码** - URL 参数编码解码
- **Unicode 转换** - Unicode 字符编码转换
- **JSON 格式化** - JSON 数据格式化与验证
- **JavaScript 格式化** - JS 代码美化格式化

### 加密/安全工具
- **MD5 Hash** - MD5 哈希值生成
- **AES 加密** - AES 加密解密工具
- **DES 加密** - DES 加密解密工具
- **RSA 加密** - RSA 非对称加密工具
- **随机密码生成** - 安全随机密码生成器

### 数据处理工具
- **JSON ↔ XML 转换** - JSON 与 XML 格式互转
- **JSON ↔ YAML 转换** - JSON 与 YAML 格式互转
- **代码对比** - 文本差异对比工具
- **时间戳转换** - Unix 时间戳与日期时间转换

### 网络工具
- **WebSocket 测试** - WebSocket 连接测试工具
- **Crontab 计算** - Cron 表达式生成与解析
- **二维码生成** - 多功能二维码生成器

### 图像工具
- **图片压缩** - 在线图片压缩优化
- **代码图片生成** - 将代码转换为精美图片

### 开发工具
- **在线代码运行** - 代码编辑运行环境
- **正则表达式** - 正则测试与匹配
- **进制转换** - 数字进制转换工具
- **XMind 脑图** - 在线思维导图制作工具

## 🚀 快速开始

### 在线使用
直接打开 `index.html` 文件即可使用所有工具。

### 本地部署
1. 克隆或下载项目
2. 在浏览器中打开 `index.html`
3. 开始使用各种工具

### 开发环境
```bash
# 无需安装依赖，纯静态 HTML/CSS/JavaScript 项目
# 所有工具都在 tools/ 目录下，可直接编辑定制
```

## 📖 使用指南

### XMind 脑图工具
- **添加节点**: 点击"添加节点"按钮或双击画布
- **连接节点**: 点击"连接节点"，然后依次选择源节点和目标节点
- **编辑节点**: 选择节点后点击"编辑节点"
- **拖动节点**: 直接拖拽节点移动位置
- **导出/导入**: 支持 JSON 格式的导出和导入

### 二维码生成器
- 支持多种内容类型：文本、网址、邮箱、电话、WiFi等
- 自定义颜色和大小
- 批量生成功能
- 历史记录保存

### 其他工具
- 大部分工具都提供实时预览功能
- 支持复制到剪贴板
- 提供使用示例和模板

## 🎨 界面特色

- **现代化设计**: 使用 Tailwind CSS 框架
- **响应式布局**: 支持桌面和移动设备
- **交互反馈**: 丰富的动画和状态提示
- **图标系统**: Font Awesome 图标库
- **暗色主题**: 部分工具支持暗色模式

## 🔧 技术栈

- **前端框架**: 纯原生 JavaScript
- **样式框架**: Tailwind CSS
- **图标库**: Font Awesome
- **代码高亮**: Prism.js
- **二维码生成**: QRCodeStyling

## 📁 项目结构

```
toolsutils/
├── index.html          # 主页面
├── README.md           # 项目说明
├── tools/              # 工具目录
│   ├── mindmap.html    # XMind 脑图工具
│   ├── qrcode.html     # 二维码生成器
│   ├── json-formatter.html # JSON 格式化
│   ├── base64.html     # Base64 编码
│   ├── timestamp.html  # 时间戳转换
│   └── ...            # 其他工具
└── assets/            # 静态资源（可选）
```

## 🌐 浏览器支持

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## 🤝 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

- [Tailwind CSS](https://tailwindcss.com/) - 优秀的 CSS 框架
- [Font Awesome](https://fontawesome.com/) - 图标库
- [QRCodeStyling](https://www.npmjs.com/package/qr-code-styling) - 二维码生成库
- [Prism.js](https://prismjs.com/) - 代码高亮库

## 📞 联系我们

如有问题或建议，请通过以下方式联系：
- 提交 GitHub Issue
- 发送邮件至开发者

---

⭐ 如果这个项目对你有帮助，请给它一个 Star！