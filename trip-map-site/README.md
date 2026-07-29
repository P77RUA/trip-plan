# 重庆 · 釜山 · 首尔行程地图

这是根据行程截图整理出的静态网页项目，可直接部署到 GitHub Pages 或 Vercel。

## 文件

- `index.html`：行程地图与时间轴，包含全部样式和脚本。
- `vercel.json`：Vercel 静态部署配置。

## 目前已整理的信息

- 9 月 6 日：重庆江北 T3 → 上海浦东 T1 → 釜山金海国际航站楼。
- 9 月 7 日：釜山海云台看海、釜山项目、卡丁车、入住 Urbanstay Busan Songdo Beach。
- 9 月 8 日：松岛缆车，转战首尔，入住 Stay JADE。
- 9 月 11 日：首尔仁川 T2 → 重庆江北 T3，9 月 12 日凌晨抵达。

## 待确认项

- 9 月 6 日晚住宿是否为海云台温德姆。
- “釜山奥莱/奥菜”项目的准确名称。
- 卡丁车具体门店、营业时间、是否需要预约。
- Stay JADE 的详细地址。
- 9 月 8 日釜山到首尔的交通方式和车次。
- 9 月 9 日、9 月 10 日首尔具体安排。

## 部署到 GitHub Pages

1. 新建 GitHub 仓库，例如 `korea-trip-map`。
2. 将本文件夹内的 `index.html`、`README.md`、`vercel.json` 推送到仓库根目录。
3. 打开仓库的 `Settings` → `Pages`。
4. `Build and deployment` 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待 GitHub Pages 构建完成。

## 部署到 Vercel

1. 打开 Vercel，新建项目。
2. 导入 GitHub 仓库。
3. Framework Preset 选择 `Other` 或保持自动识别。
4. Build Command 留空。
5. Output Directory 留空。
6. 点击 Deploy。

## 本地预览

可以直接双击 `index.html` 打开，也可以在该目录运行：

```powershell
python -m http.server 8000
```

然后访问 `http://localhost:8000`。
