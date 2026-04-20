# uni-app 鸿蒙 API 参考指南

## 一、网络请求 API

### 1.1 uni.request

```typescript
// #ifdef APP-HARMONY
// 鸿蒙平台支持
// #endif

uni.request({
  url: 'https://api.example.com/data',
  method: 'GET',
  data: { page: 1, size: 10 },
  header: {
    'Content-Type': 'application/json'
  },
  success: (res) => {
    console.log('请求成功:', res.data);
  },
  fail: (err) => {
    console.error('请求失败:', err);
  }
});

// Promise 风格
const res = await uni.request({
  url: 'https://api.example.com/data',
  method: 'GET'
});
```

---

## 二、本地存储 API

### 2.1 同步存储

```typescript
// 设置
uni.setStorageSync('token', 'abc123');
uni.setStorageSync('userInfo', { name: '张三', age: 25 });

// 获取
const token = uni.getStorageSync('token');
const userInfo = uni.getStorageSync('userInfo');

// 删除
uni.removeStorageSync('token');

// 清空
uni.clearStorageSync();
```

### 2.2 异步存储

```typescript
// 设置
uni.setStorage({
  key: 'token',
  data: 'abc123',
  success: () => console.log('存储成功')
});

// 获取
uni.getStorage({
  key: 'token',
  success: (res) => console.log(res.data)
});
```

---

## 三、页面路由 API

### 3.1 页面跳转

```typescript
// 跳转到新页面
uni.navigateTo({
  url: '/pages/detail/detail?id=123&name=test'
});

// 关闭当前页面，跳转到新页面
uni.redirectTo({
  url: '/pages/login/login'
});

// 关闭所有页面，跳转到指定页面
uni.reLaunch({
  url: '/pages/index/index'
});

// 跳转到 tabBar 页面
uni.switchTab({
  url: '/pages/home/home'
});

// 返回上一页
uni.navigateBack({
  delta: 1
});
```

### 3.2 获取页面参数

```typescript
// 在 onLoad 中获取
onLoad(options) {
  console.log('页面参数:', options.id, options.name);
}
```

---

## 四、UI 交互 API

### 4.1 消息提示

```typescript
// 轻提示
uni.showToast({
  title: '操作成功',
  icon: 'success',
  duration: 2000,
  mask: false
});

// 隐藏提示
uni.hideToast();

// 加载提示
uni.showLoading({
  title: '加载中...',
  mask: true
});

// 隐藏加载
uni.hideLoading();
```

### 4.2 模态对话框

```typescript
// 确认对话框
uni.showModal({
  title: '提示',
  content: '确定要删除吗？',
  confirmText: '确定',
  cancelText: '取消',
  success: (res) => {
    if (res.confirm) {
      console.log('用户点击确定');
    } else if (res.cancel) {
      console.log('用户点击取消');
    }
  }
});

// 操作菜单
uni.showActionSheet({
  itemList: ['选项1', '选项2', '选项3'],
  success: (res) => {
    console.log('选择:', res.tapIndex);
  }
});
```

---

## 五、图片与文件 API

### 5.1 选择图片

```typescript
uni.chooseImage({
  count: 9,  // 最多选择9张
  sizeType: ['original', 'compressed'],
  sourceType: ['album', 'camera'],
  success: (res) => {
    console.log('选择图片:', res.tempFilePaths);
  }
});
```

### 5.2 预览图片

```typescript
uni.previewImage({
  current: 0,  // 当前显示图片索引
  urls: ['url1', 'url2', 'url3']
});
```

### 5.3 保存图片

```typescript
uni.saveImageToPhotosAlbum({
  filePath: '图片路径',
  success: () => console.log('保存成功')
});
```

---

## 六、位置 API

### 6.1 获取位置

```typescript
// 需要在 manifest.json 配置权限
uni.getLocation({
  type: 'gcj02',  // 坐标系类型
  success: (res) => {
    console.log('经度:', res.longitude);
    console.log('纬度:', res.latitude);
  },
  fail: (err) => {
    console.error('获取位置失败:', err);
  }
});
```

### 6.2 打开设置

```typescript
uni.openSetting({
  success: (res) => {
    console.log('设置:', res.authSetting);
  }
});
```

---

## 七、分享 API

### 7.1 分享文本

```typescript
// #ifdef APP-HARMONY
uni.share({
  provider: 'system',
  type: 1,  // 文本类型
  summary: '这是分享的内容',
  success: () => console.log('分享成功')
});
// #endif
```

---

## 八、设备 API

### 8.1 获取设备信息

```typescript
uni.getSystemInfo({
  success: (res) => {
    console.log('平台:', res.platform);  // harmony
    console.log('系统:', res.osName);   // HarmonyOS
    console.log('版本:', res.osVersionName);
    console.log('屏幕宽度:', res.screenWidth);
    console.log('屏幕高度:', res.screenHeight);
  }
});

// 同步获取
const info = uni.getSystemInfoSync();
console.log('platform:', info.platform);
```

### 8.2 获取网络状态

```typescript
uni.getNetworkType({
  success: (res) => {
    console.log('网络类型:', res.networkType);
    // networkType: wifi / 2g / 3g / 4g / 5g / ethernet / unknown / none
  }
});
```

### 8.3 振动

```typescript
uni.vibrate({
  success: () => console.log('振动成功')
});
```

---

## 九、剪贴板 API

### 9.1 读写剪贴板

```typescript
// 设置剪贴板
uni.setClipboardData({
  data: 'Hello HarmonyOS!',
  success: () => console.log('设置成功')
});

// 获取剪贴板
uni.getClipboardData({
  success: (res) => {
    console.log('剪贴板内容:', res.data);
  }
});
```

---

## 十、登录认证 API

### 10.1 登录

```typescript
// #ifdef APP-HARMONY
uni.login({
  provider: '华为',
  success: (res) => {
    console.log('登录成功:', res.code);
  },
  fail: (err) => {
    console.error('登录失败:', err);
  }
});
// #endif
```

---

## 十一、支付 API

### 11.1 支付

```typescript
// #ifdef APP-HARMONY
uni.requestPayment({
  provider: '华为应用内支付',
  orderInfo: '订单信息',
  success: () => console.log('支付成功'),
  fail: (err) => console.error('支付失败:', err)
});
// #endif
```

---

## 十二、第三方服务 API

### 12.1 调用鸿蒙原生能力（UTS 插件）

```typescript
// 引入 UTS 插件
import { xxx } from "@/uni_modules/your-plugin";

// 调用
xxx({
  success: (res) => {},
  fail: (err) => {}
});
```

---

## 十三、API 不兼容说明

| API | 状态 | 说明 |
|-----|------|------|
| `plus` | ❌ 不支持 | 使用条件编译 |
| nvue | ⚠️ Web渲染 | 不支持原生渲染 |
| 云开发 | ⚠️ 部分支持 | 需使用条件编译 |
| native.js | ❌ 不支持 | 使用 UTS 插件替代 |

---

## 十四、常用权限配置

在 `harmony-configs/entry/src/main/module.json5` 中配置：

```json5
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.INTERNET",
        "reason": "$string:internet_reason"
      },
      {
        "name": "ohos.permission.GET_LOCATION",
        "reason": "$string:location_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "inuse"
        }
      },
      {
        "name": "ohos.permission.CAMERA",
        "reason": "$string:camera_reason"
      }
    ]
  }
}
```
