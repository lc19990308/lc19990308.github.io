# 2026-11-27 简历内容同步变更记录

## 实现过程

按新版简历 `~/Documents/刘超_前端开发工程师_简历.docx` 及事实核对底稿 `~/Documents/resume-fact-check.md` 的口径，更新主页静态简历内容。用户确认：以新简历为准重写文案、保留 8 张精选项目卡片、保持现有联系方式不变。

改动范围：`index.html`（首屏头衔/简介/统计、YS / MBSE / 星源 CRM / 系泊四张卡片、能力地图、四段职业时间线）、`station.js`（3D 面板 `EXP: 6+ YEARS` → `7 YEARS`）。未改动 JS 逻辑、CSS 与 vendor 资源。

## 验证命令与结果

- 本地服务：`python3 -m http.server 8000 --bind 127.0.0.1` → HTTP 200
- Playwright 页面快照：卡片标题/时间线/联系方式渲染正确，3D 驿站 iframe 正常连接
- 390×844 移动端视口：`scrollWidth == clientWidth == 390`，无横向溢出
- 浏览器控制台：仅本地服务 favicon.ico 404（本地无 favicon 文件，线上使用 favicon.svg，与本次改动无关）

## 遗留问题

- 未运行真实手机触摸与 Lighthouse 测量。
- 发布需在用户确认后推送 `main` 分支。

## 2026-12-15 项目经历同步

- 以用户指定 PDF 的已核验项目内容为准，更新 5 张对应卡片，新增 10 张卡片。首页原生展开区展示 15 个项目的完整背景和 101 条业绩，并校正四段职业经历的月份和实习标记。
- 通过 `git diff --check` 和 `node --check app.js`。本地静态服务使用 `python3 -m http.server 4197 --bind 127.0.0.1`，Chrome 在 1440px 和 390px 视口逐项比对项目简介、日期、背景和业绩，验证点击展开、Enter 键收起以及页面无横向溢出。
- 将项目详情样式移到首页实际加载的 `styles.css`，沿用现有颜色和间距变量。Chrome 计算样式检查覆盖展开区分隔线、标题颜色和至少 44px 的点击区域。
- 验证范围为首页项目和职业时间线，未进行实体设备测试。
