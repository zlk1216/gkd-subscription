# 合并 GKD 订阅

将 Adpro、AIsouler、aoguai（奥怪）、ganlin（甘霖）四份 GKD 规则订阅整合去重为单一 JSON5 订阅源，供 GKD（基于无障碍 + 高级选择器 + 订阅规则的自定义屏幕点击 App）使用。

## 订阅链接

**GitHub 源（直连）**

```
https://raw.githubusercontent.com/zlk1216/gkd-subscription/main/dist/gkd.json5
```

**jsDelivr 加速源（免翻墙，可能有短暂缓存延迟）**

```
https://fastly.jsdelivr.net/gh/zlk1216/gkd-subscription@main/dist/gkd.json5
```

**备用实时代理（上面两条打不开时使用）**

```
https://gh-proxy.com/https://raw.githubusercontent.com/zlk1216/gkd-subscription/main/dist/gkd.json5
```

## 规则统计

- 应用规则：965 个应用 / 3900 个规则组 / 5932 条规则
- 全局规则组：18 个
- 规则分类：14 类（开屏广告、青少年模式、更新提示、评价提示、通知提示、权限提示、局部广告、全屏广告、分段广告、综合广告、功能类、未分类、其他、定位提示）

> 合并时已剔除跨来源完全重复的规则组与重复规则；同名但前置点击链不同的规则予以保留。

## 导入方法

1. 打开 GKD App，进入「订阅」页面；
2. 点击右下角「+」，粘贴上面任一订阅链接；
3. 确认添加，等待状态变为已启用；
4. 进入「应用规则」，按需开启 / 关闭具体规则组。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `dist/gkd.json5` | 主订阅文件（GKD 导入此链接） |
| `dist/gkd.version.json5` | 版本检测文件（仅含 id 与 version，节省刷新流量） |

## 免责声明

本订阅规则仅供学习交流与个人使用，规则整理自上述公开订阅源，原版权归各作者所有。请遵守相关应用协议与法律法规，勿用于非法用途。规则可能随应用版本更新而失效，失效规则可在应用内自行关闭。
