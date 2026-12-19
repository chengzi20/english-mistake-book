# 英语错题本 · 独立版（GitHub 同步）

一个不依赖任何平台的英语错题本网页：**网页托管在 GitHub Pages，数据存在你自己的 GitHub 私有仓库**。和 WorkBuddy 完全无关。

## 架构

```
┌────────────────────────┐        GitHub API        ┌─────────────────────────┐
│  网页（index.html）     │ ◄──────────────────────► │ 数据仓库（私有 private） │
│  公开仓库 + GitHub Pages │   读写 mistake-book-     │  mistake-book-data.json │
│  你的独立网址            │   data.json（整库快照）   │  只有你能看             │
└────────────────────────┘                          └─────────────────────────┘
        │
        └── 浏览器 localStorage 离线缓存（断网也能用，联网自动同步）
```

- **网页仓库（公开）**：GitHub Pages 免费版要求仓库公开，但网页本身不含任何数据
- **数据仓库（私有）**：所有错题存在这里的一个 JSON 文件里，网页通过 GitHub API 读写，只有持有 Token 的你能访问
- **离线能力**：所有操作先写本机缓存，后台自动推送到 GitHub；断网照常用，联网自动补同步

## 部署步骤（一次性，约 10 分钟）

### 1. 创建两个仓库

登录 GitHub，创建两个新仓库（右上角 + → New repository）：

| 仓库 | 可见性 | 用途 | 示例名 |
|---|---|---|---|
| 第一个 | **Public** | 放网页，开 GitHub Pages | `english-mistake-book` |
| 第二个 | **Private** | 存错题数据 | `english-mistake-data` |

### 2. 创建 Token（只授权数据仓库）

1. GitHub → Settings → Developer settings → **Personal access tokens → Fine-grained tokens** → Generate new token
2. **Repository access** 选 *Only select repositories* → 勾选 `english-mistake-data`
3. **Permissions → Repository permissions → Contents** 设为 **Read and write**
4. 生成后复制 token（只显示一次）⚠️ 不要把 token 发给任何人或贴到任何聊天里

### 3. 上传网页并开启 Pages

1. 把本目录的 `index.html` 上传到公开仓库根目录（网页上点 Add file → Upload files 即可）
2. 仓库 Settings → Pages → Source 选 **Deploy from a branch** → Branch 选 `main` / `(root)` → Save
3. 等 1 分钟，Pages 会给出网址：`https://<你的用户名>.github.io/english-mistake-book/`

### 4. 连接数据仓库

1. 打开上面的网址，点右上角 **⚙**
2. 填入：Token、数据仓库（`你的用户名/english-mistake-data`）、分支 `main`、路径 `mistake-book-data.json`
3. 点「保存并同步」——完成 🎉

### 5. 从 WorkBuddy 迁移旧数据（如需要）

1. 打开旧的 WorkBuddy 页面 → 「导出备份」得到 JSON 文件
2. 打开新页面 → 右上角 ↑「从备份恢复」→ 选那个 JSON
3. 恢复是**只增不覆盖**的（按题干+答案去重），放心操作

## 日常使用

- **多设备**：另一台设备打开同一个网址 → ⚙ 填同样的 Token 和仓库 → 自动同步全部数据
- **备份**：GitHub 仓库本身就是备份（每次修改都有 commit 历史）；也可随时点「导出备份」存 JSON
- **数据在哪看**：数据仓库里的 `mistake-book-data.json`，或仓库的 commit 历史

## 安全说明

- Token 只保存在**你自己浏览器的 localStorage**，除 GitHub API（`api.github.com`）外不发送到任何地方
- 网页是纯静态的，没有任何后端、统计、外链
- Token 权限建议只给那一个私有仓库的 Contents 读写，泄露了也只影响那一个仓库（可随时在 GitHub 上撤销）
- 建议不要把 `index.html` 里加上你的 token 再上传（虽然页面没这功能，但注意别把 token 写进任何文件）⚠️

## 已知限制

- **冲突处理是整库「后写胜出」**：两台设备同时离线修改、且互不联网就直接覆盖推送时，以最后推送的为准（正常单人使用不会碰到）
- 浏览器缓存上限约 5MB（约几千张卡），超出时本地离线缓存可能不完整，但 GitHub 仓库里始终是全量
- GitHub API 限频 5000 次/小时，正常使用远远用不到

## 文件

- `index.html` — 整个应用（单文件，无构建、无依赖）

## 版本记录

- **v2.1**：新增「题库 Cards」管理页——搜索关键词、分类筛选、点击卡片编辑、批量改分类、批量删除

- **v2（优化版）**
  - 复习算法为 SM-2 风格 + 学习阶梯：动态难度系数 ease（记对 +0.05，模糊 -0.1，忘了 -0.2）；「忘了」记一次遗忘、本轮队尾重练，学会后按 1天→3天→×ease 阶梯回升；「模糊」进度只退 1 步、明天再复习；「会了」间隔按阶梯增长、封顶 120 天。每日一轮上限 60 张、超出顺延；遗忘过的题（lapses≥2）优先复习
  - 快速连记：录入保存后留在录入页并自动聚焦，可连续记多条
  - 统计页新增「连续学习天数」激励卡
- **v1**：从 WorkBuddy 迁出的独立版（GitHub 同步 + 离线缓存 + 备份）
