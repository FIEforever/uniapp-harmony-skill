---
name: uniapp-harmony
version: "1.0.0"
description: >
  uni-app 跨平台开发 HarmonyOS（鸿蒙 Next）应用。
  Use when developing HarmonyOS apps using HBuilderX and uni-app framework,
  writing Vue 3 code that compiles to HarmonyOS, configuring manifest.json
  for HarmonyOS, using conditional compilation (#ifdef APP-HARMONY),
  calling HarmonyOS native APIs via UTS plugins, embedding ArkUI components,
  handling permissions, signing certificates, debugging and publishing.
  Trigger keywords: uniapp, uni-app, HBuilderX, 跨平台开发, Vue3,
  鸿蒙开发, HarmonyOS, Harmony Next, APP-HARMONY, uts插件,
  嵌入ArkUI, 原生组件, 条件编译, DevEco Studio, uniCloud,
  小程序, 微信小程序, App开发, App打包, HarmonyOS签名,
  调用原生API, 调用鸿蒙API, HarmonyOS API.
read_when:
  - Developing any HarmonyOS app using uni-app framework
  - Writing Vue 3 code for HarmonyOS platform
  - Configuring uni-app project for HarmonyOS
  - Using UTS plugins to call HarmonyOS native APIs
  - Embedding ArkUI native components in uni-app
  - Setting up signing certificates for HarmonyOS
  - Debugging or publishing HarmonyOS apps
references:
  - references/uniapp-harmony-overview.md
  - references/uniapp-harmony-api.md
  - references/uniapp-harmony-components.md
---

# uni-app 开发鸿蒙（Harmony Next）Skill

> 基于 uni-app 官方文档 HBuilderX 4.27+ / uni-app 4.28+ 编写，专为跨平台开发鸿蒙应用提供完整指南。

---

## 一、基础要求速查

| 要求项 | 版本/说明 |
|--------|-----------|
| **HBuilderX** | 4.24+（推荐 4.27+，最新 4.96+） |
| **DevEco Studio** | 5.0.3.400+（根据 HBuilderX 版本对应） |
| **uni-app** | 4.28.2024092502+ |
| **Vue 版本** | **仅支持 Vue 3**（Vue 2 项目需迁移） |
| **鸿蒙系统** | API 12 以上（uni-app x 项目需 API 14+） |
| **模拟器** | API 19+，推荐 API 20+ |

---

## 二、项目创建流程

### 2.1 创建 uni-app Vue3 项目

```
HBuilderX → 文件 → 新建 → 项目 → 选择 uni-app → 填写项目名 → 选择 Vue 3
```

> ⚠️ **必须选择 Vue 3**，Vue 2 项目不支持鸿蒙平台

### 2.2 启用鸿蒙平台支持

在 `manifest.json` 中配置：
- 鸿蒙 App 模块配置 → 启用鸿蒙编译支持
- 配置应用名称、包名（bundleName）
- 配置应用版本号（versionCode / versionName）

---

## 三、开发环境配置

### 3.1 安装与配置步骤

| 步骤 | 操作 |
|------|------|
| 1 | 下载安装 [HBuilderX](https://www.dcloud.io/hbuilderx.html)（标准版或 App 开发版） |
| 2 | 安装 [DevEco Studio](https://developer.huawei.com/consumer/cn/download/deveco-studio) |
| 3 | HBuilderX → 工具 → 设置 → 运行配置 → 配置 DevEco Studio 路径 |
| 4 | 在 DevEco Studio 中创建项目并配置签名证书 |
| 5 | 从 DevEco Studio 导出 `build-profile.json5` |
| 6 | 在 uni-app 项目根目录创建 `harmony-configs/` 目录，放入 `build-profile.json5` |

### 3.2 DevEco Studio 版本对应

| HBuilderX 版本 | DevEco Studio 版本 |
|----------------|-------------------|
| 4.24+ | 5.0.3.400+ |
| 4.31+ | 5.0.3.800+ |
| 4.61+（uni-app x） | 5.0.7.100+ |
| 4.81+ | 5.1.0.849+ |

---

## 四、运行与调试

### 4.1 启动模拟器（仅 DevEco Studio）

```
DevEco Studio → 打开任意项目 → 设备管理器 → 选择模拟器 → 启动
```

### 4.2 运行到鸿蒙设备

```
HBuilderX → 运行 → 运行到手机或模拟器 → 运行到鸿蒙
```

### 4.3 缓存策略选择

| 策略 | 适用场景 |
|------|----------|
| 根据变化差量更新缓存 | 日常开发，提高构建效率 |
| 强制使用缓存，跳过编译 | 直接使用已有运行包 |
| 清空缓存 | 升级 HBuilderX 后首次运行 |

### 4.4 热重载

- **HBuilderX 4.41+**：支持代码修改后热刷更新
- **HBuilderX 4.81+（uni-app x）**：启用热重载能力
- **要求**：DevEco Studio 5.1.1.823+，否则自动回落到全量构建

### 4.5 调试方式

| 类型 | 调试方法 |
|------|----------|
| uni-app 鸿蒙调试 | 参考鸿蒙官方 Web 调试，`setWebDebuggingAccess` 自动开启 |
| uni-app x 调试 | HBuilderX 4.61+ 支持 uts/uvue/ets 断点调试 |

---

## 五、签名证书配置

### 5.1 需要的证书文件

| 文件 | 扩展名 | 说明 |
|------|--------|------|
| 私钥库文件 | `.p12` | 数字签名私钥 |
| 证书文件 | `.cer` | 华为颁发的身份证明 |
| 签名描述文件 | `.p7b` | 包名、ACL权限、设备列表等 |

### 5.2 在 HBuilderX 中配置

```
manifest.json → 鸿蒙 App 配置 → 配置调试证书/发布证书
```

### 5.3 自动申请调试证书

```
HBuilderX 4.61+ → 点击"自动申请" → 浏览器授权 → 完成配置
```

> ⚠️ 无法申请包含 ACL 权限的调试证书

---

## 六、条件编译

### 6.1 编译条件指令

```javascript
// 仅鸿蒙编译
// #ifdef APP-HARMONY
console.log("鸿蒙平台代码");
// #endif

// 仅非鸿蒙编译
// #ifndef APP-HARMONY
console.log("非鸿蒙平台代码");
// #endif

// 安卓+苹果+鸿蒙
// #ifdef APP
console.log("App平台");
// #endif

// 仅安卓+苹果（不含鸿蒙）
// #ifdef APP-PLUS
console.log("App平台(不含鸿蒙)");
// #endif
```

### 6.2 常见条件编译场景

| 场景 | 指令 |
|------|------|
| 鸿蒙特定API | `#ifdef APP-HARMONY` |
| 平台差异样式 | `#ifndef APP-HARMONY` |
| 热重载特性 | `#ifdef APP-HARMONY` |

---

## 七、UTS 插件开发（调用鸿蒙原生 API）

> HBuilderX 4.25+ 支持通过 UTS 插件调用鸿蒙原生 API 和第三方库

### 7.1 创建 UTS 插件步骤

```
右键 uni_modules → 新建 uni_modules 插件 → 填写插件名称
```

> ⚠️ 插件名称不能以 `uni-` 开头

### 7.2 配置 package.json

```json
{
  "uni_modules": {
    "your-plugin-name": {
      "uni-ext-api": {
        "uni": {
          "yourApiName": {
            "name": "yourApiName",
            "app": {
              "js": false,
              "kotlin": false,
              "swift": false,
              "arkts": true  // 开启鸿蒙支持
            }
          }
        }
      }
    }
  }
}
```

### 7.3 定义接口（interface.uts）

```typescript
export interface Uni {
  yourApiName(options: YourApiOptions): void;
}

export type YourApiOptions = {
  success?: YourApiSuccessCallback | null;
  fail?: YourApiFailCallback | null;
  complete?: YourApiCompleteCallback | null;
};

export type YourApiSuccess = { errMsg: string };
export type YourApiFail = { errMsg: string };
export type YourApiComplete = { errMsg: string };
export type YourApiSuccessCallback = (result: YourApiSuccess) => void;
export type YourApiFailCallback = (result: YourApiFail) => void;
export type YourApiCompleteCallback = (result: YourApiComplete) => void;
```

### 7.4 实现逻辑（app-harmony/index.uts）

```typescript
import { YourApiOptions } from '../interface.uts';
import hilog from '@kit.PerformanceAnalysisKit';

// 导入鸿蒙原生模块
import { xxx } from '@kit.XXX';

export function yourApiName(options: YourApiOptions) {
  try {
    // 调用鸿蒙原生 API
    // ...
    options?.success?.({ errMsg: "ok" });
  } catch (err) {
    options?.fail?.({ errMsg: err.message ?? "" });
  }
  options?.complete?.({ errMsg: "ok" });
}
```

### 7.5 调用示例

```vue
<template>
  <button @click="callNative">调用原生API</button>
</template>

<script lang="uts">
// 方式一：挂载到 uni 全局对象
import "@/uni_modules/your-plugin-name";

export default {
  methods: {
    callNative() {
      uni.yourApiName({
        success: (res) => console.log('success:', res.errMsg),
        fail: (err) => console.error('fail:', err.errMsg)
      });
    }
  }
}
</script>

<!-- 方式二：import 引入 -->
<script lang="uts">
import { yourApiName } from "@/uni_modules/your-plugin-name";

yourApiName({ /* ... */ });
</script>
```

---

## 八、嵌入 ArkUI 原生组件

> HBuilderX 4.62+ 支持将 ArkUI 原生组件嵌入 uni-app 项目

### 8.1 创建原生组件（app-harmony/button.ets）

```typescript
import { NativeEmbedBuilderOptions, defineNativeEmbed } from "@dcloudio/uni-app-runtime"

interface ButtonBuilderOptions extends NativeEmbedBuilderOptions {
  label: string
}

interface ButtonClickEventDetail {
  text: string
}

@Component
struct ButtonComponent {
  @Prop label: string
  onButtonClick?: Function

  build() {
    Button(this.label)
      .width('100%')
      .height('100%')
      .onClick(() => {
        if (this.onButtonClick) {
          this.onButtonClick({ detail: { text: 'test' } as ButtonClickEventDetail });
        }
      })
  }
}

@Builder
function ButtonBuilder(options: ButtonBuilderOptions) {
  ButtonComponent({
    label: options.label,
    onButtonClick: options?.on?.get('buttonclick')
  })
  .width(options.width)
  .height(options.height)
}

defineNativeEmbed('button', {
  builder: ButtonBuilder
})
```

### 8.2 在 index.uts 中引入

```typescript
import './button.ets'
```

### 8.3 在 Vue 页面中使用

```vue
<template>
  <embed
    class="native-button"
    tag="button"
    :options="options"
    @buttonclick="onClick"
  ></embed>
</template>

<script>
export default {
  data() {
    return {
      options: {
        label: 'hello'
      }
    }
  },
  methods: {
    onClick(e) {
      console.log('onClick', e.detail.text);
      // 更新属性需重新赋值整个 options 对象
      this.options = { label: 'world' };
    }
  }
}
</script>

<style scoped>
.native-button {
  display: block;
  width: 200px;
  height: 50px;
  margin: 10px auto;
}
</style>
```

### 8.4 WebView 之上展示（可选）

```typescript
import { NodeRenderType } from '@kit.ArkUI'

defineNativeEmbed('button', {
  builder: ButtonBuilder,
  nodeRenderType: NodeRenderType.RENDER_TYPE_DISPLAY  // 覆盖 WebView
})
```

---

## 九、权限配置

### 9.1 配置文件位置

```
harmony-configs/entry/src/main/module.json5
```

### 9.2 权限类型

| 类型 | 说明 | 示例 |
|------|------|------|
| system_grant（开放权限）| 无需用户同意 | INTERNET、VIBRATE |
| user_grant（用户授权）| 弹窗询问 | 位置定位、发送通知 |
| 敏感权限 | 需单独申请 | 修改用户目录、读取剪切板 |

### 9.3 高频权限问题

**位置定位权限**：精准定位和模糊定位必须成对出现

**读取用户文件**：鸿蒙已废弃直接读写权限，建议使用 `uni.chooseImage` / `uni.chooseFile`

---

## 十、发行打包

### 10.1 本地打包步骤

```
HBuilderX 4.28+ → 发行 → App-Harmony → 本地打包
→ 配置发布证书（如果需要）
→ 得到已签名的 .app 安装包
```

### 10.2 发布到应用市场

1. 参考鸿蒙官方文档发布到应用市场
2. 企业内部分发：申请内部测试证书 → 通过 HBuilderX 得到 .hap → 编写分发描述文件 → 上传到服务器

---

## 十一、常见问题

| 问题 | 解决方案 |
|------|----------|
| 模拟器白屏 | 重启 DevEco Studio 和项目 |
| 模拟器无法连接 | 重启电脑 |
| Java 版本不匹配 | 卸载或移除 PATH 中的 Java |
| 路径过长报错 | 缩短项目目录路径 |
| 签名证书配置错误 | 检查文件路径和密码是否正确 |
| 权限没有签名授权 | 删除 ACL 权限或申请调试证书 |
| bundleName 与证书不符 | 修改包名或重新申请证书 |
| EPERM 报错 | 去掉资源的只读属性 |
| 安装超时 | 手动删除模拟器中的旧应用 |

---

## 十二、项目目录结构

```
项目根目录/
├── unpackage/
│   ├── dist/dev/app-harmony/     ← 调试运行时的鸿蒙工程
│   └── build/app-harmony/         ← 发行打包时的鸿蒙工程
├── harmony-configs/               ← 鸿蒙配置文件
│   ├── build-profile.json5        ← 签名配置
│   └── entry/src/main/module.json5 ← 权限配置
├── pages/                         ← 页面文件
├── static/                        ← 静态资源
├── uni_modules/                   ← UTS 插件
│   └── your-plugin/
│       ├── package.json
│       └── utssdk/
│           ├── interface.uts
│           └── app-harmony/
│               ├── index.uts
│               └── *.ets          ← 原生组件
├── App.vue
├── main.js
├── manifest.json                  ← 应用配置
└── pages.json                     ← 页面路由配置
```

---

## 十三、uni-app vs 原生 ArkTS 开发对比

| 对比项 | uni-app 跨平台 | 原生 ArkTS 开发 |
|--------|---------------|----------------|
| **代码复用** | 一套代码多端运行 | 仅鸿蒙平台 |
| **性能** | 接近原生 | 最佳性能 |
| **学习成本** | Vue 开发者友好 | 需要学习 ArkTS |
| **原生能力** | 通过 UTS 插件调用 | 直接调用 |
| **生态** | 复用 uni-app 生态 | HarmonyOS 生态 |
| **适用场景** | 多端应用（App+小程序+H5）| 极致性能、高复杂度 |
| **工具链** | HBuilderX | DevEco Studio |

---

## 十四、核心开发原则

1. **Vue 3 only**：鸿蒙平台仅支持 Vue 3，Vue 2 项目需迁移
2. **UTS 优先**：调用原生能力使用 UTS 插件，比原生插件更轻量
3. **条件编译**：平台差异代码使用 `#ifdef APP-HARMONY`
4. **路径规范**：鸿蒙工程路径不能包含中文和特殊字符
5. **签名配置**：真机调试和发布需要正确配置签名证书
6. **API 兼容**：注意 uni-app API 与鸿蒙原生的差异
