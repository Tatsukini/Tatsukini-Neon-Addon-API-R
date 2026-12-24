# Tatsukini-Neon-Addon-API-R

**NEON//SCOPE 插件公共 API 层 · 稳定版（R）频道版本**

> **双版本强分离**：本仓库是稳定版频道版本；Canary 版本见 [`Tatsukini/Tatsukini-Neon-Addon-API`](https://github.com/Tatsukini/Tatsukini-Neon-Addon-API)。
> 两个版本只在每月底同步一次；当前 Canary 版本为 `1.1.0`（apiVersion 3，带 `audio.analyze` / `timeline` 包装），稳定版保持 `1.0.0`（apiVersion 1），不向下兼容旧稳定版的逻辑相反：**由稳定版在月底向上对齐 Canary**。

## 安装

NEON//SCOPE → 设置 → 插件 → 从 GitHub 安装：

```
Tatsukini/Tatsukini-Neon-Addon-API-R
```

要求 **NEON//SCOPE apiVersion 1 及以上**（当前稳定版 `1117_5` 即可加载；1117_5 使用内置插件管理，不需要外部管理器）。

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
| `version` | API 层版本号：本 R 版本为 `1`（Canary 1.1.0 为 `2`） |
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

## 与 Canary 版本的差异

- 本 R 版本面向稳定版 `1117_5` / `apiVersion 1`；不含 Canary `1.1.0` 新增的宿主扩展工具箱（`analyzeAudio` / `getAnalysis` / `timeline.*` 包装）——这些依赖 1222_04+ 的宿主 API 3。
- 月底同步时，本仓库会随稳定版一起向上对齐 Canary 当前版本；在此之前不要拿 Canary 的改动覆盖本仓库。

## 许可

GPL-3.0-or-later，与 NEON//SCOPE 稳定版频道一致（Canary 版本为 AGPL-3.0-or-later）。
