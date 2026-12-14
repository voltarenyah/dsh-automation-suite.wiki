> **只读镜像** ｜ 源文件：[docs/acceptance/2026-12-09-awp-js-components.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/acceptance/2026-12-09-awp-js-components.md) ｜ 同步于 2026-12-14 13:53
> 要改内容：点上面的源文件链接，在仓库里改完 push；下次同步会自动覆盖本页。

# 真机验收：AWP 页面内联 JavaScript 组件（2026-12-09）

对象：pilot PLC `pilot_1`，CPU **1515F-2 PN / FW V2.9**（页面页眉自报）。
页面：`C:\Users\Ansel\Documents\dsh-automation-suite\0.2.5\pilot\web\cav-a-heating.html`
生成器：pilot 的 `web-src/build.mjs`（插件 `src/web/template.ts` 组件层的原型）。
浏览器：现场浏览器；页面右上角徽标自报时间 `14:21:11`。

本文件的每条结论都来自实测，标 `【实测】`；推断标 `【推断】`。

---

## 1. 结论

| # | 结论 | 依据 |
|---|---|---|
| 1 | 内联 `<script>` 在 CPU 提供的 AWP 页面里**执行** | 徽标 `JS OK` 只有脚本运行后才会写入【实测】 |
| 2 | 单引号属性里的 `:=...:` 被服务端**替换** | 徽标 `ATTR OK` 要求同页所有 `data-value` 都不再包含未替换的读取标记【实测】 |
| 3 | Bool 灯和 °C 仪表能正常渲染 | 本页 6 个仪表全部渲染，无控制台报错【实测】 |
| 4 | `999.0` 是 PLC 真实值 | 操作员确认；组件按 `v > max(250)` 判为超量程，画满红弧，数值仍显示【实测】 |
| 5 | 页面仍自包含 | 无外部 CSS/JS/图片请求；运行时内联【实测】 |

这两个未知项在 2026-12-01 的验收里还是 `【待验证】`：

- “JS 能否在 AWP 页面里跑”——手册允许，但没有实测；
- “属性内 `:=` 能否被替换”——语法上是文本替换，但没有真机证据。

本次两个都变成 `【实测】`。

---

## 2. 现场证据

![Pilot heating page with JS gauges](https://raw.githubusercontent.com/voltarenyah/dsh-automation-suite/main/docs/acceptance/2026-12-09-awp-js-components.png)

- 右上角：`JS OK · ATTR OK · 14:21:11`；
- 四个 `17.05 °C`：0–250 量程的 6.8%，针在左侧，短绿弧；
- 两个 `999.0 °C`：满量程红弧；数值 `999.0` 保留；
- 页眉 CPU 时钟显示 2012 年，属于 PLC 侧时间设置，与页面渲染无关。

---

## 3. 对插件实现的含义

插件 `web_page_generate` 的 `layout.components` 采用与原型相同的双通道：

- 优先读单引号 `data-value=':="DB".Tag:'`；
- 属性没被替换时回退到 `.v b` 里的文本读；
- 徽标 `JS OK · ATTR OK` / `ATTR MISS` 直接把结果告诉操作员；
- 组件只在只读页；pilot 的配方写入页仍保持零 JS（`awp-write.mjs` 的 `script_on_write_page`）。

本地预览还验证了回退路径：把所有 `data-value` 改成未替换的读取标记后，徽标显示 `ATTR MISS`，
灯和表仍从文本渲染。本次真机是 `ATTR OK`，所以没有触发回退。

**仍未验**：插件自己生成的页面还没有做这次真机下载。本次证明的是 CPU / 浏览器行为与原型页面；
插件输出已通过 `validateAwp` 与单测，但仍建议在下一轮用同一台 pilot PLC 做一次 smoke test。

---

## 4. 边界与后续

- `components.html` 的 `data-probe` 单页本次没有单独截图；本页 `ATTR OK` 已覆盖属性替换。
- `999.0` 在原型里只是“满量程红弧”；插件的移植版已加 `is-over` / `is-under`，并显示
  `OVER · 0–250 °C` / `UNDER · 0–250 °C` 标签，待下一轮真机确认。
- 本页 20.7 KB，远低于 64 KB 的 AWP 文件上限；6 个仪表 + 外壳仍只有上限的三分之一。
- 组件不是 HMI 替代品：只读、无写路径、无趋势；趋势/高频刷新仍应走 HMI / OPC UA。

