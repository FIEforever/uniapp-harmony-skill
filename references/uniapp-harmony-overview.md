# uni-app 鸿蒙开发概述与入门指南

## 一、uni-app 鸿蒙支持概述

| 项目 | 说明 |
|------|------|
| **支持起始版本** | HBuilderX 4.27（2024年10月18日） |
| **uni-app 版本** | 4.28.2024092502+ |
| **Vue 版本要求** | 仅支持 Vue 3 |
| **目标平台** | Harmony Next（纯血鸿蒙） |

### 核心优势

- **一套代码多端运行**：同时支持 iOS、Android、鸿蒙、小程序、H5 等
- **降低学习成本**：Vue 开发者可直接上手，无需学习 ArkTS
- **生态复用**：复用 uni-app 成熟的插件市场和组件库
- **简化工具链**：主要使用 HBuilderX，减少 IDE 切换

---

## 二、开发环境准备

### 2.1 必需工具

| 工具 | 下载地址 | 版本要求 |
|------|----------|----------|
| HBuilderX | https://www.dcloud.io/hbuilderx.html | 4.24+（推荐 4.27+） |
| DevEco Studio | https://developer.huawei.com/consumer/cn/download/deveco-studio | 5.0.3.400+ |
| 鸿蒙真机/模拟器 | DevEco Studio 内置 | API 12+ |

### 2.2 鸿蒙开发者账号

1. 访问 https://developer.huawei.com/consumer/cn/
2. 注册并登录开发者账号
3. 在 AppGallery Connect 创建应用获取 bundleName

---

## 三、快速开始

### 3.1 创建项目

```
1. HBuilderX → 文件 → 新建 → 项目
2. 选择 uni-app → 填写项目名称
3. 选择 Vue 版本：Vue 3
4. 点击创建
```

### 3.2 启用鸿蒙平台

在 `manifest.json` 中：
- 鸿蒙 App 模块配置 → 启用鸿蒙编译支持
- 配置应用名称（appName）
- 配置应用包名（bundleName）
- 配置版本号（versionCode / versionName）

### 3.3 配置签名证书

**方式一：HBuilderX 自动申请（HBuilderX 4.61+）**

```
manifest.json → 鸿蒙 App 配置 → 配置调试证书 → 自动申请
```

**方式二：手动配置**

1. 在 DevEco Studio 中创建项目并配置签名
2. 导出 `build-profile.json5` 到 `harmony-configs/` 目录

### 3.4 运行项目

```
HBuilderX → 运行 → 运行到手机或模拟器 → 运行到鸿蒙
```

---

## 四、uni-app 鸿蒙项目结构

```
project/
├── unpackage/
│   ├── dist/dev/app-harmony/     ← 调试工程目录
│   └── build/app-harmony/         ← 发行工程目录
├── harmony-configs/               ← 鸿蒙配置
│   ├── build-profile.json5        ← 签名配置
│   └── entry/src/main/module.json5 ← 权限配置
├── pages/                         ← 页面文件
│   └── index/
│       └── index.vue
├── static/                        ← 静态资源
├── App.vue                        ← 应用入口
├── main.js                        ← 主入口
├── manifest.json                   ← 应用配置
├── pages.json                     ← 页面路由
└── uni_modules/                   ← UTS 插件
```

---

## 五、基础页面示例

### index.vue

```vue
<template>
  <view class="container">
    <text class="title">uni-app 鸿蒙应用</text>
    <button @click="showToast">点击提示</button>
    <view class="list">
      <view v-for="item in list" :key="item.id" class="item">
        <text>{{ item.name }}</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      list: [
        { id: 1, name: '鸿蒙开发' },
        { id: 2, name: 'uni-app 跨平台' },
        { id: 3, name: 'Vue 3' }
      ]
    }
  },
  onLoad() {
    console.log('页面加载');
  },
  methods: {
    showToast() {
      uni.showToast({
        title: 'Hello HarmonyOS!',
        icon: 'success'
      });
    }
  }
}
</script>

<style>
.container {
  padding: 20px;
}
.title {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 20px;
}
.list {
  margin-top: 20px;
}
.item {
  padding: 10px;
  border-bottom: 1px solid #eee;
}
</style>
```

---

## 六、条件编译

### 6.1 平台判断

```javascript
// #ifdef APP-HARMONY
console.log('当前在鸿蒙平台');
// #endif

// #ifndef APP-HARMONY
console.log('当前在非鸿蒙平台');
// #endif
```

### 6.2 平台差异代码

```javascript
// #ifdef APP-HARMONY
import { xxx } from '@kit.XXX'; // 鸿蒙原生模块
// #endif

// #ifdef MP-WEIXIN
const db = wx.cloud.database(); // 微信云开发
// #endif
```

---

## 七、API 兼容性说明

### 7.1 支持的 API

| 模块 | API | 说明 |
|------|-----|------|
| 网络 | `uni.request` | HTTP 请求 |
| 存储 | `uni.setStorage/getStorage` | 本地存储 |
| 路由 | `uni.navigateTo/reLaunch` | 页面跳转 |
| UI | `uni.showToast/Modal` | 交互提示 |
| 文件 | `uni.chooseImage` | 图片选择 |
| 位置 | `uni.getLocation` | 获取位置（需权限） |

### 7.2 不支持的 API

| API | 说明 | 替代方案 |
|-----|------|----------|
| `plus` | App 特有 API | 使用条件编译 |
| nvue 原生渲染 | 编译后为 Web 渲染 | 使用 Vue 组件 |

---

## 八、常见问题

### Q1: 为什么必须用 Vue 3？

A: 鸿蒙平台采用新的渲染架构，仅支持 Vue 3 语法。Vue 2 项目需要迁移到 Vue 3。

### Q2: 可以同时开发小程序吗？

A: 可以。uni-app 的优势就是一套代码多端运行，但需要注意平台差异代码。

### Q3: 性能如何？

A: 鸿蒙端采用原生渲染方案，性能优于 WebView 渲染，接近原生应用。

### Q4: 如何调用鸿蒙原生能力？

A: 通过 UTS 插件调用鸿蒙原生 API，包括系统能力和第三方库。

---

## 九、学习路径建议

| 阶段 | 内容 | 建议时长 |
|------|------|----------|
| 入门 | 环境搭建 + Hello World | 30分钟 |
| 基础 | 页面开发 + 组件使用 | 1-2天 |
| 进阶 | API 调用 + 条件编译 | 2-3天 |
| 深入 | UTS 插件开发 + 原生组件 | 持续学习 |
