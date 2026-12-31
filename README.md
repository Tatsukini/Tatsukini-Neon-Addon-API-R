# Tatsukini-Neon-Addon-API-R

**NEON//SCOPE 插件公共 API 层 · 稳定版（R）频道版本**

> **双版本强分离**：本仓库是稳定版频道版本；Canary 版本见 [`Tatsukini/Tatsukini-Neon-Addon-API`](https://github.com/Tatsukini/Tatsukini-Neon-Addon-API)。
> Stable 和 Canary 分别维护。月底同步须经过宿主兼容性验收。

## 安装

NEON//SCOPE → 设置 → 插件 → 从 GitHub 安装：

```
Tatsukini/Tatsukini-Neon-Addon-API-R
```

此候选版要求 **Stable 宿主 API 3**。稳定版 1117_5 和 1228_01 保留使用 v1.0.1。

> 它是**可选**的。别的插件应先检测 `window.TatsukiniNeonAddon` 是否存在，不存在就退回自己的实现——不要硬依赖它。

## 用法

```js
const api = window.TatsukiniNeonAddon;
if (api) {
  const bands = api.spectrumBands(frame, 64);   // Float32Array，0–1
  ctx.fillStyle = api.withAlpha('#FF4F8B', 0.6);

  const off = api.register('my-plugin/palette', ['#FF4F8B', '#37D8FF']);
  api.get('my-plugin/palette');
  off();
}
```

### 工具

| 成员 | 说明 |
| --- | --- |
| `version` | 公共工具层版本 `2`，宿主接口 `hostApiVersion` 为 `3` |
| `scope` | 注入方插件的 id@version |
| `clamp(v, a, b)` | 数值钳制 |
| `lerp(a, b, t)` | 线性插值 |
| `withAlpha(hex, alpha)` | 十六进制色 + 透明度 → `rgba()` |
| `spectrumBands(frame, n)` | 把 `frame.freqL` / `freqR` 的 dB 频谱按对数分布压成 n 段 0–1 |
| `debounce(fn, ms)` | 防抖，最小间隔 16 ms |
| `waitFor(check, {timeout, interval})` | 轮询直到 `check()` 返回真值，超时返回 `null` |
| `prefixedLog(pluginId)` | 带插件前缀的 `console.log` |

### 注册表

| 成员 | 说明 |
| --- | --- |
| `register(name, value)` | 挂一项，返回注销函数 |
| `get(name, fallback)` | 取一项 |
| `list()` | 列出所有已注册的名字 |

注册表在进程内共享；热重载本插件时保留已有注册项，只替换工具层。

## 1.2.3 兼容范围

配合新版宿主，从 R 1.0.1 热更新时保留本次会话的注册项。注册项不跨频道继承，也不写入磁盘。

Stable API 3 候选版使用此版。旧宿主 1117_5、1228_01 使用 v1.0.1，尚未发布的 R 候选版不替换历史版本。
公共工具层 v2 提供 capabilities、hasCapability、registerShader、scenes、setStageOutput、analyzeAudio、getAnalysis、addTimelineEffects、addTimelineCue、generatedTimelineCues 和 removeTimelineGenerated。

## 许可

本组件适用 GPL-3.0-or-later。宿主与其他组件分别以各自的 LICENSE 为准。
