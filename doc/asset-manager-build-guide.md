# 个人资产管理器 · 制作过程文档

> 目标：手把手带你从 0 做出一个 Vue 3 + TypeScript 的个人资产管理 Web 应用。
> 主题：管理你的实体资产（5060 显卡、键鼠、相机、耳机、外设...），含价值追踪、保修提醒、使用打卡。
> 本文档**不包含完整代码**，重点是"做什么、为什么、怎么思考"，代码自己去写印象更深。

---

## 📐 项目概览

### 技术栈
| 类型 | 选型 | 理由 |
|---|---|---|
| 框架 | Vue 3.5 + `<script setup>` | 当前主流，Composition API 让逻辑可组合 |
| 语言 | TypeScript（严格模式） | 类型即文档，IDE 智能提示 |
| 构建 | Vite 6 | 启动快、HMR 丝滑 |
| 路由 | vue-router 4（hash 模式） | 静态部署友好 |
| 状态 | Pinia + `@vueuse/core` 的 `useStorage` | 自动同步 localStorage |
| 样式 | Tailwind CSS v4 + OKLCH 颜色 | 主题化、零配置 |
| 表单 | vee-validate 4 + zod | schema 复用 |
| 类型 | zod | schema 单一来源 → 类型 + 校验 + 表单 |
| 图标 | lucide-vue-next | 树摇友好 |
| 图表 | @unovis/vue | 比 recharts 轻，API 接近 d3 |
| 通知 | Web Notification API | 浏览器原生 |
| 加密 | SubtleCrypto（SHA-256） | 浏览器原生 |
| 持久化 | localStorage | 离线优先 |

### 6 个 Tab
1. **总览**：资产总览卡片 + 即将保修到期 + 价值趋势
2. **资产库**：网格卡片展示所有资产
3. **价值**：贬值曲线 + 价值分布饼图 + 月度开销柱状图
4. **使用**：今日使用打卡
5. **提醒**：保修到期 + 保养提醒
6. **设置**：数据导入导出 + 主题切换 + 提醒配置

### 目录结构（参照 [src/](../src/)）
```
asset-manager/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── public/
├── docs/                          # 你正在读的这份文档的位置
└── src/
    ├── main.ts                    # 入口
    ├── App.vue                    # 根组件
    ├── env.d.ts                   # Vue/Vite 类型扩展
    ├── assets/
    │   └── main.css               # Tailwind v4 + 设计 token
    ├── router/
    │   └── index.ts               # 6 个 Tab 路由
    ├── lib/
    │   ├── types.ts               # zod schema + 推导类型 ⭐灵魂
    │   ├── presets.ts             # 首次启动示例数据
    │   ├── utils.ts               # cn() 等
    │   ├── hash.ts                # SHA-256
    │   └── format.ts              # 日期/价格格式化
    ├── stores/
    │   └── appData.ts             # Pinia + useStorage ⭐唯一数据源
    ├── services/
    │   ├── types.ts               # HealthService 接口（前后端切换点）
    │   ├── localStorageService.ts # localStorage 实现
    │   ├── httpService.ts         # 远端骨架
    │   └── index.ts               # 工厂（按 VITE_DRIVER 切换）
    ├── api/
    │   └── httpClient.ts          # fetch 封装
    ├── composables/
    │   ├── useAppData.ts          # store 门面
    │   ├── useCategoryCrud.ts     # 分类 CRUD + 级联
    │   ├── useAssetCrud.ts        # 资产 CRUD + 级联
    │   ├── useUsageLogCrud.ts     # 打卡 ⭐联动统计
    │   ├── useValueSnapshotCrud.ts# 价值快照
    │   ├── useReminderCrud.ts     # 提醒
    │   ├── useStreak.ts           # 连续使用天数
    │   └── useReminders.ts        # Web Notification 定时
    └── components/
        ├── AppShell.vue           # 底部 Tab 栏 + RouterView
        ├── AssetCard.vue          # 资产卡片
        ├── AddAssetDialog.vue     # 资产表单弹窗
        ├── ValueChart.vue         # 折线图
        ├── CategoryPieChart.vue   # 饼图
        ├── DataExport.vue         # JSON 导入导出
        ├── tabs/
        │   ├── TabHome.vue
        │   ├── TabAssets.vue
        │   ├── TabValue.vue
        │   ├── TabUsage.vue
        │   ├── TabReminders.vue
        │   └── TabSettings.vue
        └── ui/                    # 自建 shadcn-vue 风格
            ├── Button.vue
            ├── Card.vue
            ├── Input.vue
            ├── Select.vue
            ├── Dialog.vue
            ├── Badge.vue
            ├── Tabs.vue
            └── ...
```

---

## 🚧 Phase 0：准备与设计（半天）

> 这一阶段**不写代码**，全在思考。磨刀不误砍柴工。

### 0.1 确认开发环境
- Node 版本 ≥ 20.19（[package.json](../package.json) 里的 `engines` 字段）
- 一个顺手的 IDE（VS Code + Volar 插件）
- 浏览器（Chrome / Edge，用于 DevTools）

### 0.2 脑暴领域模型
拿张纸，画出你的资产长什么样。先不要想技术，把所有"字段"列出来：
- 一件 5060 显卡需要记录什么？（名称、品牌、型号、购入日期、购入价、序列号、保修期、当前状态、照片、备注、标签...）
- 一副耳机呢？（同上，可能多个"数量"）
- 一本书呢？（同上，可能没有保修）

**思考点**：
- 哪些字段是**所有资产都有的**？（公共字段）
- 哪些是**特定分类才有的**？（比如"显卡"有显存，"耳机"有降噪）
- 用 zod 的 `discriminatedUnion`（判别联合）还是简单可空字段？（**建议先用可空字段**，简单优先）

### 0.3 决定数据关系
- Category（一）→ Asset（多）：分类属于一对多
- Asset（一）→ UsageLog（多）：使用记录属于一对多
- Asset（一）→ ValueSnapshot（多）：价值快照属于一对多
- Asset（一）→ Reminder（多）：保修提醒属于一对多

**思考点**：
- 删除 Category 时，下面的 Asset 怎么办？（**级联删除**）
- 删除 Asset 时，它的 Logs/Snapshots/Reminders 怎么办？（**级联删除**）
- 这是**最常踩的坑**：忘了级联，结果库里全是"孤儿数据"

### 0.4 设计 token 选色
Tailwind v4 用 OKLCH 定义颜色，比 RGB/HEX 视觉更均匀：
- 主色（薄荷绿 / 琥珀 / 蓝灰）— 选一个让你**不疲劳**的色
- 状态色：success（绿）、warning（橙）、destructive（红）— 标准化
- 中性色：5-7 个灰度

**思考点**：
- 这个应用你会天天打开看自己资产，**配色要耐看**（避免高饱和）
- 暗色模式要不要？（v4 暗色模式非常简单，建议加）

### 0.5 准备示例数据
打开 [src/lib/presets.ts](../src/lib/presets.ts) 的写法，自己列 3-5 个真实资产：
- 一张 5060（显卡分类，2025 年购入，¥4999）
- 一副 WH-1000XM5（耳机分类，2024 年购入，¥2399）
- 一把 HHKB（键盘分类，2023 年购入，¥2380）
- ...

**这一步很重要**：有真实数据，UI 才有"形"，你才知道字段够不够用。

✅ **Phase 0 验收**：能口述出"一件资产长什么样、有哪些关系、删一个会牵连什么"。

---

## 🦴 Phase 1：项目骨架（1-2 天）

> 目标：浏览器能看到 6 个空 Tab 切换，Tailwind 主题生效。

### 1.1 脚手架

**操作**：
```bash
npm create vue@latest
# 选项：TypeScript Yes / Router Yes / Pinia Yes / 其他 No
cd asset-manager
npm install
```

**思考点**：
- 选 TypeScript 时启用**严格模式**（[tsconfig.app.json](../tsconfig.app.json) 里 `strict: true`）
- `<script setup>` 是默认写法，无需额外配置

**易错点**：
- ❌ 不要选 Vitest / E2E / JSX，我们用不到
- ❌ 不要选 ESLint + Prettier 同时上（先把项目跑通，再加规范）

### 1.2 装依赖
```bash
# 样式
npm i tailwindcss @tailwindcss/vite
# 工具
npm i @vueuse/core
# 图标
npm i lucide-vue-next
# 类型与校验
npm i zod
npm i vee-validate @vee-validate/zod
# 图表
npm i @unovis/vue @unovis/ts
# Toast
npm i vue-sonner
```

**思考点**：
- **每个包都有明确用途**，不要被"也许以后会用到"诱惑
- 装完后 `package.json` 大约 15 个依赖就够了

### 1.3 Tailwind v4 配置
参考 [src/assets/main.css](../src/assets/main.css)：

**关键步骤**：
1. `vite.config.ts` 里加 `@tailwindcss/vite` 插件
2. `main.css` 顶部 `@import "tailwindcss";`
3. 在 `@theme` 块定义你的设计 token
4. 用 OKLCH 写颜色（不是 hex）

**思考点**：
- Tailwind v4 的核心改进：**配置在 CSS 里**，不再要 `tailwind.config.js`
- 设计 token 用 CSS 变量，方便 JS 端读（图表要拿颜色变量）

### 1.4 路由表
抄 [src/router/index.ts](../src/router/index.ts) 的结构。

**关键决策**：
- 用 `createWebHashHistory`（hash 模式）— 静态部署稳
- 6 个 Tab 都用 `() => import('@/components/tabs/...')` 懒加载
- `scrollBehavior: () => ({ top: 0 })` — 切 Tab 时滚到顶

**思考点**：
- **不**在 router 里加 `beforeEach` 鉴权（如果未来要做，先不做）
- 6 个 Tab 是**平铺**路由，详情/弹窗走组件状态，不是嵌套路由

### 1.5 AppShell + 底部 Tab 栏
仿 [src/components/AppShell.vue](../src/components/AppShell.vue) 写。

**结构**：
```
<header> 顶部（应用名 + 当前 Tab 标题）</header>
<main>   <RouterView /> </main>
<nav>    6 个 Tab 按钮（高亮当前）</nav>
```

**思考点**：
- 移动优先的布局（flex column，header/main/nav 上下分布）
- 桌面端可以加 max-width 居中
- 当前 Tab 高亮的判断：`route.path === '/assets'`

### 1.6 通用 UI 原子组件
先做这 5 个（[components/ui/](../src/components/ui/)）：
- `Button`（variant: primary / secondary / ghost / destructive）
- `Card`（Card / CardHeader / CardBody）
- `Input`（受控、含 label / error）
- `Badge`（variant: success / warning / destructive / neutral）
- `Icon`（封装 lucide，统一管理图标尺寸）

**思考点**：
- 这套组件用 `class-variance-authority` (CVA) 写 variant
- 用 `tailwind-merge` + `clsx` 做 class 合并（封装到 `cn()` 函数）
- **先做最少够用**，不要一上来就做 20 个组件

✅ **Phase 1 验收**：
- `npm run dev` 起来
- 6 个 Tab 切换正常，底部高亮跟随
- 切到一个 Tab，在里面写个 `<h1 class="text-primary">测试</h1>` 能看到主题色

---

## 📊 Phase 2：数据骨架（3-5 天）⭐最关键

> 目标：能创建一张"5060 显卡"卡片，并在总览页看到。

### 2.1 zod schema — 项目灵魂
[src/lib/types.ts](../src/lib/types.ts) 是整个项目**最重要的文件**。

**思考点**：
- **先有 schema，再有类型，再有 UI**（类型驱动）
- zod schema 同时是 3 样东西：
  1. TS 类型（`z.infer<typeof X>`）
  2. 运行时校验（`X.parse(data)`）
  3. 表单校验（vee-validate 复用）
- 一个 schema 多处复用是 zod 的核心价值

**设计步骤**：
1. 先按 Phase 0 的脑暴，写出所有 schema
2. 把关联字段用 ID 引用（**不**直接嵌对象，**不**直接嵌数组 — 用 ID 关联）
3. 必填 vs 可选要严格区分（`z.string()` vs `z.string().optional()`）
4. 枚举状态用 `z.enum([...])`，别用 magic string
5. 日期统一用 ISO 字符串（`'2025-06-13'`），别用 `Date` 对象（不序列化）

**易错点**：
- ❌ `z.string()` 接受空串，要用 `z.string().min(1)` 强制非空
- ❌ 数字字段忘了 `.nonnegative()`，负数会通过
- ❌ 关联字段忘了 zod 校验 ID 是否存在（不在 schema 校验，运行时检查）

### 2.2 Pinia store + useStorage
[src/stores/appData.ts](../src/stores/appData.ts)。

**关键设计**：
- 一个 `useAppDataStore`，暴露整个 `appData` 对象
- 对象结构：
  ```
  appData = {
    categories: Category[],
    assets: Asset[],
    usageLogs: UsageLog[],
    valueSnapshots: ValueSnapshot[],
    reminders: Reminder[],
    settings: Settings,
  }
  ```
- 用 `useStorage('asset-manager-data', defaultData)` 包一层
- 跨 Tab 同步：`useStorage` 默认监听 `storage` 事件，**自动**支持

**思考点**：
- **整个应用只有这一个 store**（不要按页面拆 store）
- composables 从 store 派生，不要单独存 state
- `settings` 里放主题、提醒时间、是否启用通知等用户偏好

**易错点**：
- ❌ 把 `Date` 对象放进 `useStorage`（`JSON.stringify` 会丢信息）
- ❌ store 里直接写业务逻辑（应该交给 composables）
- ❌ 忘了在 dev 时清空 localStorage 的入口

### 2.3 第一个 composable：useCategoryCrud
[src/composables/useCategoryCrud.ts](../src/composables/useCategoryCrud.ts)

**composable 的本质**：从 store 派生出"操作某一类数据"的方法集合。

**设计模式**：
```ts
// 伪代码，不是真代码
function useCategoryCrud() {
  const store = useAppDataStore()
  
  const categories = computed(() => store.appData.categories)
  
  function add(input) { /* ... */ }
  function update(id, patch) { /* ... */ }
  function remove(id) { /* ... */ }  // 这里要级联
  function getById(id) { /* ... */ }
  
  return { categories, add, update, remove, getById }
}
```

**思考点**：
- 返回**响应式**的（computed / ref），不是普通对象
- 写操作要**整体替换**（`assets.value = [...]`），不要 mutation（Vue 响应式不友好）
- ID 生成用 `crypto.randomUUID()`（现代浏览器都支持）

**易错点**：
- ❌ 返回普通对象（不是响应式），UI 不更新
- ❌ 改了数组某项没触发响应（要整体替换）
- ❌ 删除时忘了级联（看 Phase 0 设计的级联关系）

### 2.4 第一个 CRUD UI：添加分类
[src/components/AddCategoryDialog.vue](../src/components/AddCategoryDialog.vue)（或者直接内嵌表单，先不做 Dialog）

**用 vee-validate + zod**：
- 表单校验 schema 直接 `import { CategorySchema } from '@/lib/types'`
- 不用写两份校验（手写一份 + zod 一份）
- 错误信息用 zod 的 message，UI 用 vee-validate 的 `useField`

**思考点**：
- **同一个 zod schema，3 个地方用**：
  1. `CategorySchema.parse(data)` — 存 store 前校验
  2. `useForm({ validationSchema: toTypedSchema(CategorySchema) })` — 表单校验
  3. `z.infer<typeof CategorySchema>` — 推导出类型给 TS 用
- 错误提示用 vue-sonner 顶部 toast

**易错点**：
- ❌ 在表单上写 `required` HTML 属性（HTML 校验跟 zod 重复，会出双错误信息）
- ❌ 表单提交忘了 preventDefault
- ❌ 没处理 loading 状态（防双击）

✅ **Phase 2 验收**：
- 能创建一个分类（比如"显卡"）
- 在总览页能看到这个分类
- 刷新页面数据还在
- 表单空字段提交会提示"必填"

---

## 🧠 Phase 3：核心业务（5-7 天）

> 目标：能录入多件资产、做打卡联动、看到价值曲线。

### 3.1 资产 CRUD（最复杂的一个）
[src/composables/useAssetCrud.ts](../src/composables/useAssetCrud.ts)

**字段最多**（看 Phase 0 设计的）：
- 基础：name / categoryId / brand / model
- 财务：purchaseDate / purchasePrice
- 状态：status
- 保修：warrantyExpiresAt（可选）
- 照片：photos（base64，先不上传，先支持选择本地图片转 base64）
- 其他：tags / notes / serialNumber

**表单分步**：
- 别一次塞进一个超长表单
- 用 `Tabs` 或 `Stepper` 分 3 步：基本信息 / 财务 / 其他
- vee-validate 的 `setFieldValue` 配合多步

**思考点**：
- **状态变更要不要记录历史**？（先不做，YAGNI）
- **照片怎么存**？（先 base64 + localStorage；容量超了再做缩略图）
- **批量导入**？（先不做，导出做了再说）

### 3.2 价值快照
[src/composables/useValueSnapshotCrud.ts](../src/composables/useValueSnapshotCrud.ts)

**核心交互**：
- 在资产详情页有一个"记录当前估值"按钮
- 弹窗输入当前估值 + 估值来源（"闲鱼成交价 / eBay / 自己估"）
- 存为 `ValueSnapshot`，含日期 + 金额

**思考点**：
- 一个资产对应**多个**快照（按时间序列）
- 算"贬值率"：`(purchasePrice - latestSnapshot.value) / purchasePrice / monthsHeld`
- 自动算**总价值**：每个资产取最新快照，没有快照用购入价

### 3.3 资产卡片组件
[src/components/AssetCard.vue](../src/components/AssetCard.vue)

**UI 设计**：
- 卡片顶部：缩略图（或分类图标）+ 名称 + 状态 badge
- 卡片中部：购入价 / 当前估值 / 持有月数
- 卡片底部：标签 + 保修剩余天数
- 点击：进入详情（先用 Dialog，未来可独立路由）

**思考点**：
- 列表 vs 网格：资产多了用网格，少了用列表
- 排序：默认按购入日期降序
- 筛选：按分类、按状态、按标签
- 搜索：按名称/品牌/型号

### 3.4 使用打卡（联动核心）
[src/composables/useUsageLogCrud.ts](../src/composables/useUsageLogCrud.ts)

**核心逻辑**：
- 每天每件资产一条 log（日期 + 在用/闲置/出借）
- 切换状态：toggle 行为（今天在用 → 点一下变闲置）
- **联动**：状态切换时自动更新资产的状态字段（latest status）

**思考点**：
- **每天第一条 log 是创建，后续是更新**（用 upsert）
- **跨午夜**怎么办？用本地日期，不存时间
- **补卡**怎么办？允许在历史日期补（日期作为主键的一部分）

**易错点**：
- ❌ 同一资产同一天能创建多条（要用 `assetId + date` 复合主键）
- ❌ 删 log 时忘了回滚资产状态

### 3.5 连续使用天数（算法题）
[src/composables/useStreak.ts](../src/composables/useStreak.ts)

**算法思路**：
1. 把所有 log 按日期排序
2. 从今天往前数，连续多少天是"在用"
3. 中间断了就停止

**思考点**：
- **今天没打卡**算不算断？（建议：今天没打卡不打断昨天的 streak，断了要等到昨天都没打卡）
- **补卡**算不算连续？（建议：补卡也更新 streak）
- 写**单元测试**（vitest，如果时间充裕）

### 3.6 保修提醒
[src/composables/useReminderCrud.ts](../src/composables/useReminderCrud.ts) + [useReminders.ts](../src/composables/useReminders.ts)

**两个 composable 分工**：
- `useReminderCrud`：增删改查 Reminder 实体
- `useReminders`：定时器 + Web Notification 调度

**自动生成 Reminder**：
- 创建资产时，如果 `warrantyExpiresAt` 存在 → 自动生成一条
- 在 `warrantyExpiresAt - 30天` 时触发提醒

**通知调度**：
- 用 `setInterval` 每分钟检查一次（轻量）
- 用 Notification API，请求权限一次
- 用 localStorage 记录"今天已经通知过"（防重复）

**思考点**：
- **权限被拒怎么办**？降级为页面内 banner 提醒
- **后台标签页**会不会触发？现代浏览器限制很严，建议用 Page Visibility API
- **跨天**怎么办？监听 `visibilitychange` 重新算

✅ **Phase 3 验收**：
- 能录入 3 件真实资产（5060、耳机、键盘）
- 每天能在"使用" Tab 打卡
- 详情页能看到"连续使用 X 天"
- 录入 2 次价值快照后，图表能画出来

---

## 📈 Phase 4：图表与可视化（2-3 天）

> 目标：贬值曲线、价值分布、月度开销三个图都能跑。

### 4.1 折线图：单资产贬值曲线
[src/components/ValueChart.vue](../src/components/ValueChart.vue)

**用 @unovis/vue**：
- 数据：valueSnapshots 按日期升序
- X 轴：日期
- Y 轴：金额
- 多条线：购入价（水平线）+ 实际估值

**思考点**：
- 图表颜色**走设计 token**（CSS 变量），不要硬编码 hex
- 鼠标 hover 显示具体值
- 没数据时显示空状态

### 4.2 饼图：分类价值分布
[src/components/CategoryPieChart.vue](../src/components/CategoryPieChart.vue)

**数据**：
- 按 categoryId 聚合，所有资产最新估值求和
- 显示"显卡 60% / 耳机 25% / 键盘 15%"

**思考点**：
- 没资产时显示引导创建
- 点击扇区跳到该分类筛选

### 4.3 柱状图：月度开销
[src/components/MonthlySpendingChart.vue](../src/components/MonthlySpendingChart.vue)

**数据**：
- 按 purchaseDate 所在月份分组
- 求和每月购入总金额
- 显示最近 12 个月

**思考点**：
- 没数据月份怎么处理？（显示为 0 还是跳过？）
- 用"按月滚动"还是"按年聚合"？

### 4.4 总览卡片
[src/components/StatsCards.vue](../src/components/StatsCards.vue)

4 个数字卡片：
- 资产总数
- 总价值（最新估值之和）
- 即将保修到期（30 天内）
- 本月新增

✅ **Phase 4 验收**：
- 录入了 3 件资产 + 多个价值快照
- 3 个图都能渲染
- 鼠标交互正常

---

## 🎨 Phase 5：打磨（3-5 天）

> 目标：从"能跑"到"好用"。

### 5.1 数据导入导出
[src/components/DataExport.vue](../src/components/DataExport.vue)

**导出**：
- 把 `appData` `JSON.stringify`，加日期戳，触发下载
- 文件名：`asset-manager-backup-2025-06-13.json`

**导入**：
- 选文件 → `FileReader` → `JSON.parse` → **zod 校验** → 询问是否覆盖
- 校验失败要友好提示（哪个字段错）

**思考点**：
- 导入前**必须**校验 schema，避免导入乱数据把 store 搞坏
- 提供"合并"和"覆盖"两种模式
- 大文件（>5MB）要提示

### 5.2 搜索与筛选
[src/components/AssetFilterBar.vue](../src/components/AssetFilterBar.vue)

**功能**：
- 搜索框：按名称/品牌/型号模糊匹配
- 分类筛选：下拉
- 状态筛选：下拉
- 标签筛选：多选 chip
- 排序：按日期/价格/名称

**实现**：
- 用 `computed` 派生 `filteredAssets`
- 不要 mutation 原始 `assets`

**思考点**：
- 搜索防抖（300ms）— 用 `@vueuse/core` 的 `useDebounceFn`
- 筛选条件持久化到 URL query（可选，复杂）

### 5.3 暗色模式
[src/assets/main.css](../src/assets/main.css)

**Tailwind v4 实现**：
- `@theme` 里定义 `.dark` 变体
- store 里 `settings.theme: 'light' | 'dark' | 'auto'`
- 用 `@vueuse/core` 的 `useColorMode` 简化

**思考点**：
- **不要**用 `dark:` 前缀（v4 用 `dark:` 仍可用，但更推荐 CSS 变量）
- 图表颜色要随主题切换
- 切换要平滑过渡

### 5.4 加载与空状态

**3 种状态都要有**：
- `loading`：骨架屏或 spinner
- `empty`：引导创建（"还没有资产，点击创建"）
- `error`：友好错误页（"数据加载失败，点此重试"）

**思考点**：
- **空状态是最好的引导**，用插画 + 一句话 + CTA 按钮
- 错误状态要给出"下一步"建议

### 5.5 键盘快捷键（可选）

**用 `@vueuse/core` 的 `useEventListener`**：
- `n` → 新建资产
- `/` → 聚焦搜索
- `1`-`6` → 切 Tab
- `Esc` → 关闭弹窗

### 5.6 移动端适配

**思考点**：
- 弹窗在移动端改成全屏
- 表格用横向滚动或卡片化
- 触摸目标 ≥ 44px

✅ **Phase 5 验收**：
- 数据能导入导出
- 暗色模式正常
- 所有页面有空/加载/错误 3 态
- 移动端能正常使用

---

## 🚀 Phase 6：上线（1-2 天）

### 6.1 静态资源优化
- 图片用 webp 格式
- 字体子集化（如果用了自定义字体）
- 移除 console / debugger
- Source map 关闭（生产）

### 6.2 构建
```bash
npm run build
# 产物在 dist/
```

### 6.3 部署选项
- **Vercel / Netlify**：拖 dist 即可
- **GitHub Pages**：开 Pages 选 `dist/`
- **Cloudflare Pages**：同上
- **自己的服务器**：nginx 指 `dist/`

**注意**：因为用了 hash 模式，部署到任何静态托管都没问题。

### 6.4 域名（可选）
- 买一个便宜的（`yourname-assets.com`）
- Cloudflare DNS 解析

---

## 📚 关键设计决策记录

> 这些是"为什么这么做"的设计哲学，面试/分享都用得上。

### 决策 1：local-first 而不是云优先
- **好处**：离线可用、隐私好、不依赖后端
- **代价**：多设备同步难（未来可用 Cloudflare KV / Supabase 解决）
- **判断标准**：如果是"个人用 + 隐私敏感"，local-first 永远优先

### 决策 2：zod schema 单一来源
- **好处**：改 schema 一次，类型/校验/表单全跟着变
- **代价**：学习曲线（zod 语法）
- **替代**：手写 interface + 手写校验函数（重复、易错）

### 决策 3：Service 抽象层
- **好处**：未来切换前后端只改一个地方
- **当前状态**：实现只用了 localStorage，HTTP 是骨架
- **判断标准**：当"换数据源"成为可能时，就提前抽象

### 决策 4：Pinia 单 store + composables 派生
- **好处**：所有数据一处管理，composable 灵活组合
- **替代**：每个模块独立 store（隔离好但难共享）
- **判断标准**：数据实体 ≤ 10 个用单 store

### 决策 5：Composables 而不是 Mixins
- **Vue 3 已废弃 mixin**，composable 替代：
  - 显式依赖（参数传入）
  - 无命名冲突
  - 类型友好

### 决策 6：CSS 变量 + OKLCH
- **OKLCH** 比 RGB 视觉均匀，主题切换平滑
- **CSS 变量** 让 JS 也能读（图表颜色）
- **Tailwind v4** 进一步简化配置

---

## ⚠️ 易错点清单（重要！）

> 提前知道这些坑，能省你一半调试时间。

### 数据层
- ❌ 把 `Date` 对象存进 store（`JSON.stringify` 丢信息，**用 ISO 字符串**）
- ❌ 关联字段直接嵌对象（**用 ID 引用**）
- ❌ 删除时忘了级联（**Phase 0 设计的级联关系要落地**）
- ❌ 用 `push` / `splice` 改数组（**整体替换** `array.value = [...]`）
- ❌ 忘了给 ID 字段用 `crypto.randomUUID()`（手写 ID 容易重复）

### 响应式
- ❌ 解构 `reactive` 对象丢响应性（**用 `ref` 或 `toRefs`**）
- ❌ `computed` 内部有副作用（**computed 必须纯**）
- ❌ `watch` 没指定 deep / immediate 选项导致不触发

### 表单
- ❌ HTML 原生 `required` + zod 校验冲突（**只留 zod**）
- ❌ 提交按钮没禁用，重复提交
- ❌ 错误信息硬编码在 UI（**错误信息放 zod schema**）

### Tailwind v4
- ❌ 还在用 `tailwind.config.js`（**v4 配置在 CSS**）
- ❌ 用 hex 颜色（**用 OKLCH**）
- ❌ 暗色模式用 `dark:` 前缀（**v4 推荐用 CSS 变量切换**）

### TypeScript
- ❌ `any` 满天飞（**用 `unknown` + 类型守卫**）
- ❌ zod schema 没推导类型（**`type X = z.infer<typeof XSchema>`**）

### 通用
- ❌ 做完 Phase 2 不测就往下做（**每个 Phase 必验收**）
- ❌ 一次性写完所有代码再调试（**小步快跑，每步验证**）
- ❌ 不用真实数据测试（**录真实资产才会暴露字段缺失**）

---

## 🧪 每个 Phase 的验收清单（速查）

| Phase | 验收标志 |
|---|---|
| 0 | 能口述领域模型 + 数据关系 + 级联策略 |
| 1 | 6 Tab 切换 + 主题色生效 |
| 2 | 能创建分类 + 数据持久化 + 表单校验 |
| 3 | 能创建资产 + 打卡联动 + streak 计算 |
| 4 | 3 个图表正常渲染 |
| 5 | 导入导出 + 暗色模式 + 3 态完整 |
| 6 | 部署到公网能访问 |

---

## 📖 推荐学习资源

### 必读文档
- [Vue 3 官方文档](https://cn.vuejs.org/) — 中文版
- [Pinia 官方文档](https://pinia.vuejs.org/zh/)
- [Zod 官方文档](https://zod.dev/)
- [Tailwind CSS v4 文档](https://tailwindcss.com/docs)
- [vue-router 文档](https://router.vuejs.org/zh/)

### 进阶
- [Vue 3 深入浅出](https://cn.vuejs.org/guide/extras/reactivity-in-depth.html) — 响应式原理
- [TypeScript 高级类型](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
- [VueUse 工具集](https://vueuse.org/) — 必装

### 调试工具
- Vue Devtools（Chrome 插件 / 项目已装 `vite-plugin-vue-devtools`）
- 浏览器 DevTools 的 Application 标签看 localStorage
- 浏览器 Console 直接试 `JSON.parse(localStorage.getItem('asset-manager-data'))`

---

## 🗓 整体时间估算

| 阶段 | 时间 | 累计 |
|---|---|---|
| Phase 0 准备 | 半天 | 0.5 天 |
| Phase 1 骨架 | 1-2 天 | 2.5 天 |
| Phase 2 数据 ⭐ | 3-5 天 | 7.5 天 |
| Phase 3 业务 | 5-7 天 | 14.5 天 |
| Phase 4 图表 | 2-3 天 | 17.5 天 |
| Phase 5 打磨 | 3-5 天 | 22.5 天 |
| Phase 6 上线 | 1-2 天 | 24.5 天 |

**总计**：3-4 周做完一个有完整功能的个人项目，**不包含优化和重构**。

---

## 💡 给自己的几个提醒

1. **不要追求完美，先完成**。Phase 1-2 完成时，UI 丑一点没关系，跑通就行。
2. **录真实数据**。录 5060、录耳机、录你真有的东西。这比任何教程都管用。
3. **卡住超过 30 分钟就求助**。死磕是美德，但项目死磕是拖延。
4. **每个 Phase 结束就 commit**。git 记录你的进步，未来回看很有成就感。
5. **写完后再加 1 个 Phase 7：重构**。所有功能完成后再回头看代码，你会发现一堆"当时怎么这么写"的点。

---

> 文档版本：v1.0 · 2025-06-13
> 配套项目：[vitalis-ui 原项目](../)
> 制作这个项目时遇到问题，随时回来翻这份文档。
