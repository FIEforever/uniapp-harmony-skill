# uniapp HarmonyOS Dev Skill

[!["Star"](https://img.shields.io/github/stars/FIEforever/uniapp-harmony-skill?style=social)](https://github.com/FIEforever/uniapp-harmony-skill)
[!["Fork"](https://img.shields.io/github/forks/FIEforever/uniapp-harmony-skill?style=social)](https://github.com/FIEforever/uniapp-harmony-skill)
[!["License"](https://img.shields.io/github/license/FIEforever/uniapp-harmony-skill)](LICENSE)

> AI Agent 的 uni-app 跨平台开发 HarmonyOS（鸿蒙 Next）专家技能库，深度整合 HBuilderX / Vue 3 / UTS 插件 / ArkUI 组件，让 AI 助手秒变 uni-app 鸿蒙开发专家。

---

## What is this?

本项目是一套面向 AI 编程助手（如 Trae、Cursor、Claude Code 等）的 **uni-app 鸿蒙开发专家技能（Skill）**，以 Markdown 文件的形式提供 AI 运行时所需的全部开发规范、API 参考和最佳实践。

简单说：**让 AI 帮你用 uni-app 写 HarmonyOS 代码时，AI 不再「一知半解」，而是真正懂鸿蒙、写得对、写得好的专家级助手。**

---

## Why?

开发 uni-app 鸿蒙应用时，你是不是遇到过这些情况：

- AI 不知道 HBuilderX 4.27+ 才支持鸿蒙平台
- AI 不知道必须使用 Vue 3（Vue 2 项目需迁移）
- AI 不了解 UTS 插件调用鸿蒙原生 API 的方法
- AI 不知道如何嵌入 ArkUI 原生组件
- AI 写的条件编译指令不正确
- AI 不熟悉鸿蒙签名证书配置

**本 Skill 解决了这些问题。** 它源自 uni-app 官方文档，经过系统性整理、结构化输出，专为 AI 运行时优化。

---

## Features

| 模块 | 内容 | 亮点 |
|------|------|------|
| **环境配置** | HBuilderX + DevEco Studio + 签名证书 | 版本对应表 + 自动申请证书 |
| **项目结构** | uni-app 鸿蒙目录规范 | harmony-configs 完整配置 |
| **组件体系** | 视图/表单/媒体/导航组件 | 鸿蒙兼容对照表 |
| **API 参考** | 网络/存储/路由/UI/设备 | Promise 风格 + 回调风格 |
| **UTS 插件** | 调用鸿蒙原生 API | 完整插件开发流程 |
| **ArkUI 嵌入** | 原生组件嵌入 uni-app | HBuilderX 4.62+ 新特性 |
| **条件编译** | `#ifdef APP-HARMONY` | 平台差异代码处理 |
| **调试发行** | 热重载 + 签名打包 | 常见问题解决方案 |

---

## File Structure

```
uniapp-harmony-skill/
├── SKILL.md                               # 主入口 - Skill 配置与触发词
├── README.md                              # 本文件
├── LICENSE                                # MIT 开源协议
├── .gitignore                             # Git 忽略配置
└── references/
    ├── uniapp-harmony-overview.md         # 开发概述与入门
    ├── uniapp-harmony-api.md              # API 参考指南
    └── uniapp-harmony-components.md       # 组件参考指南
```

---

## Quick Start

### 1. Download

Clone 本仓库：

```bash
git clone https://github.com/FIEforever/uniapp-harmony-skill.git
cd uniapp-harmony-skill
```

或者直接下载 [ZIP](https://github.com/FIEforever/uniapp-harmony-skill/archive/refs/heads/main.zip)。

### 2. Import to Your AI Editor

#### Trae（推荐）

1. 打开 Trae → **设置** → **规则和技能**
2. 点击 **创建** → 选择 **上传 SKILL.md 或 .zip**
3. 上传本仓库压缩包，或直接将 `uniapp-harmony-skill` 文件夹导入
4. 选择类型（全局/项目）→ 确认

或者复制到 Trae 全局技能目录：

```bash
# Windows
C:\Users\<YourName>\.trae-cn\skills\uniapp-harmony\

# macOS / Linux
~/.trae-cn/skills/uniapp-harmony/
```

#### Cursor / Claude Code

将 `SKILL.md` 内容复制到对应的 Custom Instructions 或 Project Instructions 中。

### 3. Verify

在 AI 助手中发送：

> "帮我用 uni-app 开发一个鸿蒙应用，包含登录页面和列表页面"

如果 AI 使用 `manifest.json` 配置、UTS 插件、或者条件编译指令回复，说明 Skill 已生效。

---

## Supported AI Editors

| Editor | Support Status | Import Method |
|--------|---------------|---------------|
| **Trae** | ✅ 完整支持 | 上传 zip / 目录导入 |
| **Cursor** | ✅ 兼容 | Custom Instructions |
| **Claude Code** | ✅ 兼容 | `--project` + SKILL.md |
| **Windsurf** | ✅ 兼容 | Project Rules |
| **其他 Claude-based** | ✅ 兼容 | 复制 SKILL.md 内容 |

---

## Key References

### 环境要求速查

```bash
HBuilderX: 4.24+（推荐 4.27+）
DevEco Studio: 5.0.3.400+
Vue 版本: 仅支持 Vue 3
鸿蒙系统: API 12+
```

### 条件编译

```javascript
// 仅鸿蒙编译
// #ifdef APP-HARMONY
console.log("鸿蒙平台代码");
// #endif

// 仅非鸿蒙编译
// #ifndef APP-HARMONY
console.log("非鸿蒙平台代码");
// #endif
```

### UTS 插件调用原生 API

```typescript
// 引入插件
import { xxx } from "@/uni_modules/your-plugin";

// 调用
xxx({
  success: (res) => {},
  fail: (err) => {}
});
```

---

## Documentation Versions

| Version | Date | Highlights |
|---------|------|-----------|
| v1.0 | 2026-04-20 | 初始版本：环境配置 + API + 组件 + UTS插件 + ArkUI嵌入 |

---

## Contributing

欢迎提交 Issue 和 Pull Request！

- 发现 API 错误或有更新？提交 Issue 或直接 PR
- 有更好的代码示例？欢迎分享
- 想添加新模块？先提 Discussion 讨论

---

## References

本 Skill 内容整理自以下优质文档：

- [uni-app 鸿蒙开发专题 - uni-app 官网](https://uniapp.dcloud.net.cn/tutorial/harmony/dev.html)（官方文档首页）
- [运行和发行 - uni-app 官网](https://uniapp.dcloud.net.cn/tutorial/harmony/runbuild.html)（2025-07-11，详细运行环境配置）
- [调用鸿蒙原生API - uni-app 官网](https://uniapp.dcloud.net.cn/tutorial/harmony/native-api.html)（UTS 插件开发指南）
- [嵌入鸿蒙原生组件 - uni-app 官网](https://uniapp.dcloud.net.cn/tutorial/harmony/native-component.html)（HBuilderX 4.62+ 原生组件嵌入）
- [uniapp跨平台开发HarmonyOS NEXT应用初体验 - 腾讯云](https://cloud.tencent.com/developer/article/2529286)（2025-06-08，实战经验分享）
- [uniapp极速上手鸿蒙开发 - 阿里云](https://developer.aliyun.com/article/1656756)（2025-03-13，环境配置保姆级教程）
- [HBuilderX 下载](https://www.dcloud.io/hbuilderx.html)（官方下载地址）
- [DevEco Studio 下载](https://developer.huawei.com/consumer/cn/download/deveco-studio)（华为官方）

---

## License

[MIT License](LICENSE) - 随意使用，Star 和 Fork 是最好的支持！

---

> Made with ❤️ for the HarmonyOS Developer Community
