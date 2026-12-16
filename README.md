<p align="center">
  <img src="assets/seen-icon.png" width="112" alt="Seen app icon">
</p>

<h1 align="center">Seen</h1>

<p align="center">让美好瞬间持续流动。</p>

<p align="center">
  <a href="https://github.com/Damaris-bot/seen-macos/releases/latest">
    <strong>下载 Seen 2.0.0 for macOS →</strong>
  </a>
</p>

Seen 是一个完全在本地运行的 Mac 实况照片工具，可以把视频中的一段变成 Apple 实况照片，或导出华为/安卓动态照片。

可以选择高光片段、旋转方向、封面、调色、画幅和原声，并直接保存到照片 App 或导出到本地文件夹。

## 2.0.0 新功能

- 全新粉白极简首页与 Seen 品牌图标
- 视频调色：清透、暖阳、胶片、黑白等预设
- 光效与颜色细调：鲜亮度、曝光、高光、阴影、亮度、对比度、黑点、饱和度、色温和色调
- RGB 与单通道曲线调色，支持控制点、直方图和实时预览
- 左侧画面实时展示调色、封面与画幅处理后的最终效果
- 调色与画幅设置分页操作栏
- 保存到照片 App，或直接选择文件夹导出 Apple 实况的 JPG + MOV
- 免费导出 10 次；Seen Pro 为 ¥9.90 永久买断，不限次数导出
- 购买状态、免费次数和匿名设备凭证使用本地偏好存储，避免重复钥匙串请求

实况拼图仍在打磨中，当前版本仅以“敬请期待”展示，不开放入口。

## 功能

- 导入 MOV、MP4 等本地视频
- 选择最长 3 秒的动态片段
- 向左、向右旋转 90°
- 在时间轴上选择封面，或导入已经修好的图片
- 支持 Apple 实况照片与 JPG + MOV 配对导出
- 支持华为/安卓动态 JPG 导出
- 朋友圈、小红书、抖音和 Instagram 画幅
- 关闭原声，导出文件同步移除音轨
- 全程本地处理，不上传视频、照片或编辑内容

## 下载与安装

国内推荐直接下载：

[Seen 2.0.0 macOS 安装包](https://damaris-tools.oss-cn-shanghai.aliyuncs.com/seen/releases/2.0.0/Seen-2.0.0-macOS.zip)

备用入口：[GitHub Releases](https://github.com/Damaris-bot/seen-macos/releases/latest)。

SHA256：

```text
6c473e8212208c0314edebd82c14177e142669940e18c5bd2c7fcd3dea527ff4
```

1. 解压 ZIP。
2. 把 `Seen.app` 拖入“应用程序”。
3. 首次启动时，如果 macOS 提示无法验证开发者，请前往“系统设置 → 隐私与安全性”，找到 Seen 并点击“仍要打开”。
4. 第一次保存到照片时，允许 Seen 添加照片。

## 系统要求

- Apple 芯片 Mac（M1/M2/M3/M4 等）
- macOS 14 或更高版本

当前版本尚未提供 Intel、Windows 或 Universal 版本。

## 隐私与购买

Seen 没有账号、统计 SDK 或媒体云端上传。视频读取、裁剪、封面截取、调色和元数据写入都在本机完成。

只有在购买或校验 Seen Pro 权益时，应用才会访问爱猹收支付代理，发送随机匿名设备标识和权益查询请求。购买状态与匿名设备凭证保存在 App 本地偏好域中，服务端校验结果是权益事实来源。

如果用户自己开启了“照片”App 的 iCloud 照片同步，保存后的项目可能由系统按既有设置参与同步；这不是 Seen 发起的上传。

## 当前限制

- 尚未完成 Apple Developer ID 公证
- 只提供 Apple 芯片构建
- 没有自动更新
- Windows 版尚未实现
- 实况拼图尚未开放

## 版本记录

- 2.0.0：视频调色与曲线、画幅分页、全新首页、Seen Pro、保存到照片与文件夹
- 1.9.2：文案、正式 Bundle ID、汝窑天青视觉
- 1.9.1：原声开关与静音导出
- 1.9.0：汝窑天青视觉与艺术字
- 1.8.0：现代纯净瓷器视觉
- 1.7.0：Seen 品牌重构
- 1.6.0：安卓动态照片和平台画幅

---

Seen 的源代码保存在私有项目 `Damaris-bot/seen-source`。本仓库仅用于产品说明、版本记录与应用下载。
