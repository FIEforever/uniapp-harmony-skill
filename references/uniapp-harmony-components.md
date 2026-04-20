# uni-app 鸿蒙组件参考指南

## 一、基础组件

### 1.1 视图容器

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `view` | 视图容器 | ✅ 支持 |
| `scroll-view` | 可滚动视图 | ✅ 支持 |
| `swiper` | 轮播组件 | ✅ 支持 |
| `match-media` | 响应式媒体查询 | ✅ 支持 |
| ` movable-area` | 可移动区域 | ✅ 支持 |
| `movable-view` | 可移动视图 | ✅ 支持 |

```vue
<!-- 基础视图 -->
<view class="container">
  <text>Hello HarmonyOS</text>
</view>

<!-- 可滚动视图 -->
<scroll-view scroll-y class="scroll-view">
  <view v-for="item in list" :key="item.id">
    {{ item.name }}
  </view>
</scroll-view>

<!-- 轮播 -->
<swiper class="swiper" indicator-dots autoplay>
  <swiper-item v-for="(img, index) in images" :key="index">
    <image :src="img" mode="aspectFill" />
  </swiper-item>
</swiper>
```

### 1.2 基础内容

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `text` | 文本 | ✅ 支持 |
| `rich-text` | 富文本 | ✅ 支持 |
| `icon` | 图标 | ✅ 支持 |
| `progress` | 进度条 | ✅ 支持 |

```vue
<!-- 文本 -->
<text class="title">uni-app 鸿蒙</text>
<text class="price">¥{{ price }}</text>

<!-- 图标 -->
<icon type="success" size="26" color="#07c160" />

<!-- 进度条 -->
<progress percent="80" show-info stroke-width="8" />
```

---

## 二、表单组件

### 2.1 输入类

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `input` | 输入框 | ✅ 支持 |
| `textarea` | 多行输入框 | ✅ 支持 |
| `radio` | 单选框 | ✅ 支持 |
| `checkbox` | 多选框 | ✅ 支持 |
| `switch` | 开关 | ✅ 支持 |
| `slider` | 滑动条 | ✅ 支持 |
| `picker` | 选择器 | ✅ 支持 |

```vue
<!-- 输入框 -->
<input
  v-model="username"
  type="text"
  placeholder="请输入用户名"
  @input="onInput"
  @blur="onBlur"
/>

<!-- 多行输入 -->
<textarea
  v-model="content"
  placeholder="请输入内容"
  :maxlength="200"
  auto-height
/>

<!-- 单选 -->
<radio-group @change="onRadioChange">
  <label v-for="item in options" :key="item.value">
    <radio :value="item.value" />
    <text>{{ item.label }}</text>
  </label>
</radio-group>

<!-- 多选 -->
<checkbox-group @change="onCheckboxChange">
  <label v-for="item in options" :key="item.value">
    <checkbox :value="item.value" />
    <text>{{ item.label }}</text>
  </label>
</checkbox-group>

<!-- 开关 -->
<switch :checked="isEnabled" @change="onSwitchChange" />

<!-- 滑动条 -->
<slider
  :value="progress"
  min="0"
  max="100"
  show-value
  @change="onSliderChange"
/>

<!-- 选择器 -->
<picker
  mode="selector"
  :range="options"
  :value="selectedIndex"
  @change="onPickerChange"
>
  <view class="picker">
    当前选择: {{ options[selectedIndex] }}
  </view>
</picker>
```

### 2.2 表单提交

```vue
<form @submit="onSubmit" @reset="onReset">
  <view class="form-item">
    <text>姓名</text>
    <input name="name" v-model="form.name" />
  </view>
  <view class="form-item">
    <text>性别</text>
    <radio-group name="gender">
      <radio value="male">男</radio>
      <radio value="female">女</radio>
    </radio-group>
  </view>
  <button form-type="submit">提交</button>
  <button form-type="reset">重置</button>
</form>
```

---

## 三、媒体组件

### 3.1 图片

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `image` | 图片 | ✅ 支持 |
| `video` | 视频 | ✅ 支持 |
| `camera` | 相机 | ✅ 支持 |
| `live-player` | 直播播放 | ✅ 支持 |

```vue
<!-- 图片 -->
<image
  src="/static/logo.png"
  mode="aspectFill"
  :lazy-load="true"
  @error="onImageError"
  @load="onImageLoad"
/>

<!-- 视频 -->
<video
  :src="videoUrl"
  :controls="true"
  :autoplay="false"
  :loop="false"
  :enable-danmu="true"
  :danmu-list="danmuList"
  object-fit="contain"
  @play="onPlay"
  @pause="onPause"
  @ended="onEnded"
/>

<!-- 相机 -->
<camera
  device-position="back"
  flash="auto"
  @stop="onCameraStop"
  @error="onCameraError"
/>
```

### 3.2 音视频相关

```vue
<!-- 音频播放 -->
<audio
  :src="audioUrl"
  :controls="true"
  :autoplay="false"
  :loop="false"
  @play="onAudioPlay"
  @pause="onAudioPause"
/>
```

---

## 四、导航组件

### 4.1 页面导航

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `navigator` | 页面链接 | ✅ 支持 |

```vue
<!-- 跳转页面 -->
<navigator url="/pages/detail/detail?id=123" open-type="navigate">
  <text>跳转到详情页</text>
</navigator>

<!-- 跳转 tabBar -->
<navigator url="/pages/index/index" open-type="switchTab">
  <text>跳转到首页</text>
</navigator>

<!-- 返回上一页 -->
<navigator open-type="navigateBack" delta="1">
  <text>返回</text>
</navigator>
```

---

## 五、地图组件

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `map` | 地图 | ✅ 支持 |

```vue
<map
  id="map"
  :latitude="latitude"
  :longitude="longitude"
  :scale="14"
  :markers="markers"
  :polyline="polyline"
  :circles="circles"
  :controls="controls"
  :show-location="true"
  @markertap="onMarkerTap"
  @callouttap="onCalloutTap"
  @regionchange="onRegionChange"
/>
```

---

## 六、Canvas 组件

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `canvas` | 画布 | ✅ 支持 |

```vue
<canvas
  type="2d"
  id="myCanvas"
  canvas-id="myCanvas"
  :style="{ width: canvasWidth + 'px', height: canvasHeight + 'px' }"
  @touchstart="onTouchStart"
  @touchmove="onTouchMove"
  @touchend="onTouchEnd"
/>
```

```javascript
// 获取 Canvas 实例
const query = uni.createSelectorQuery().select('#myCanvas');
query.fields({ node: true, size: true }, (res) => {
  const canvas = res.node;
  const ctx = canvas.getContext('2d');
  // 绘图操作
}).exec();
```

---

## 七、开放能力组件

### 7.1 网页容器

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `web-view` | 网页容器 | ✅ 支持 |

```vue
<web-view
  src="https://example.com"
  :fullscreen="false"
  :webview-styles="webviewStyles"
  @message="onWebViewMessage"
  @load="onWebViewLoad"
  @error="onWebViewError"
/>
```

### 7.2 嵌入原生组件（HBuilderX 4.62+）

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `embed` | 嵌入原生组件 | ✅ 支持 |

```vue
<embed
  tag="button"
  :options="embedOptions"
  @buttonclick="onEmbedClick"
  class="native-component"
/>
```

---

## 八、界面操作组件

### 8.1 滚动选择器

| 组件 | 说明 | 鸿蒙支持 |
|------|------|----------|
| `picker-view` | 滚动选择器 | ✅ 支持 |

```vue
<picker-view
  :value="selectedIndex"
  @change="onPickerViewChange"
  class="picker-view"
>
  <picker-view-column>
    <view v-for="item in options" :key="item">
      {{ item }}
    </view>
  </picker-view-column>
</picker-view>
```

### 8.2 滑动操作

```vue
<!-- 可滑动菜单（结合 movable-area 使用） -->
<movable-area>
  <movable-view
    direction="horizontal"
    :inertia="true"
    :out-of-bounds="true"
  >
    <view class="content">
      <text>滑动查看操作</text>
    </view>
    <view class="actions">
      <text class="delete">删除</text>
    </view>
  </movable-view>
</movable-area>
```

---

## 九、组件属性差异说明

### 9.1 样式兼容性

| 样式 | Web | 鸿蒙 |
|------|-----|------|
| flex | ✅ 支持 | ✅ 支持 |
| 绝对定位 | ✅ 支持 | ✅ 支持 |
| 动画 | ✅ 支持 | ✅ 支持 |
| CSS 变量 | ⚠️ 部分 | ✅ 支持 |
| 复杂选择器 | ⚠️ 限制 | ⚠️ 限制 |

### 9.2 事件差异

| 事件 | 鸿蒙支持 | 说明 |
|------|----------|------|
| `@tap` | ✅ | 点击事件 |
| `@longpress` | ✅ | 长按事件 |
| `@touchstart` | ✅ | 触摸开始 |
| `@touchmove` | ✅ | 触摸移动 |
| `@touchend` | ✅ | 触摸结束 |
| `@transitionend` | ✅ | 过渡结束 |

---

## 十、实用组件示例

### 10.1 卡片列表

```vue
<template>
  <view class="card-list">
    <view
      v-for="item in list"
      :key="item.id"
      class="card"
      @click="onCardClick(item)"
    >
      <image class="card-image" :src="item.image" mode="aspectFill" />
      <view class="card-content">
        <text class="card-title">{{ item.title }}</text>
        <text class="card-desc">{{ item.description }}</text>
        <view class="card-footer">
          <text class="card-price">¥{{ item.price }}</text>
          <button class="card-btn" size="mini">购买</button>
        </view>
      </view>
    </view>
  </view>
</template>

<style scoped>
.card-list {
  padding: 20rpx;
}
.card {
  background: #fff;
  border-radius: 16rpx;
  overflow: hidden;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.08);
}
.card-image {
  width: 100%;
  height: 400rpx;
}
.card-content {
  padding: 24rpx;
}
.card-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
  display: block;
  margin-bottom: 12rpx;
}
.card-desc {
  font-size: 26rpx;
  color: #666;
  display: block;
  margin-bottom: 20rpx;
}
.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.card-price {
  font-size: 36rpx;
  color: #ff6034;
  font-weight: bold;
}
</style>
```

---

## 十一、注意事项

1. **组件名大小写**：在 HBuilderX 中组件名建议使用小写
2. **动态组件**：避免使用动态组件，可能存在兼容性问题
3. **slot 插槽**：支持默认 slot、命名 slot
4. **原生组件限制**：`camera`、`live-player` 等需要真机调试
5. **Canvas 限制**：建议使用 `type="2d"` 获取新版本 Canvas API
