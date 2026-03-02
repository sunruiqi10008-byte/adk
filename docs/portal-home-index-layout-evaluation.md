# Index 界面（PortalHome）内容区卡片布局评估报告

## 一、当前实现概览

Index 对应路由 `/`、`/index`，组件为 `PortalHome.vue`。内容区包含两块卡片区域：

### 1.1 AI 生成结果区（ai-grid）

- **网格**：`grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 16px`
- **卡片**：`ai-card`，封面区固定比例 + 悬停遮罩「去编辑」
- **封面比例**：固定 **3:4**（`padding-top: 133.33%`）
- **图片**：`object-fit: cover`
- **数据**：`aiImages: string[]`（仅图片 URL，无宽高信息）

### 1.2 全部模板区（template-grid）

- **网格**：`grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 20px`
- **卡片**：`template-card`，封面 + 价格标签 + 悬停「使用模板」+ 信息区（标题、作者、浏览/点赞）
- **封面比例**：固定 **3:4**（`padding-top: 133.33%`）
- **图片**：`item.thumb || item.cover`，缺图时 `template-placeholder` 占位
- **数据**：`allTemplates` 来自 `api.home.getTempList`，类型为 `IGetTempListData[]`（含 `width`、`height`、`cover`、`thumb`、`title` 等）

### 1.3 后端数据类型（api/home）

`IGetTempListData` 已包含：`id, cover, thumb?, title, width, height, state, url, ...`。列表接口已返回宽高，但当前模板卡片**未使用**宽高做比例，仍用统一 3:4。

### 1.4 已有优点

| 项目 | 说明 |
|------|------|
| 无封面容错 | 模板卡片使用 `item.thumb \|\| item.cover`，无图时占位图标 |
| 标题过长 | `template-name` 使用 `white-space: nowrap` + `text-overflow: ellipsis` |
| 标题/作者兜底 | 模板使用 `(item as any).title \|\| '未命名模板'`、`author \|\| '未知作者'` |
| 数字兜底 | `views \|\| 0`、`likes \|\| 0`，并用 `formatNumber` 展示 |
| 价格展示 | 无价或 0 显示 Free，否则 ¥xx |
| 空状态 | 无模板时展示空状态插图与文案 |
| 加载态 | `v-loading="loading"` |
| 响应式 | 多断点调整 grid 列数与间距 |

---

## 二、接入后端与多样形状素材后的可用性评估

### 2.1 不同形状素材的适配性

| 维度 | 当前表现 | 结论 |
|------|----------|------|
| **横图（16:9、4:3）** | 放入 3:4 框内，上下会被裁 | ✅ 可用，以裁剪换统一高度 |
| **竖图（3:4、9:16）** | 3:4 与当前比例一致或略裁；9:16 左右会裁 | ✅ 海报类 3:4 体验好 |
| **长条/异形** | 一律裁成 3:4，重要内容可能被裁 | ⚠️ 依赖 cover，无按比例适配 |
| **正方形（1:1）** | 在 3:4 框内上下裁或留白（实际为 cover 裁切） | ✅ 可用 |

**小结**：与 MyDesign 类似，采用**固定 3:4 + object-fit: cover**，**布局稳定、不错位**。接口已返回 `width/height`，若需「按素材真实比例展示」可在模板卡片上根据 `width/height` 动态设置封面比例，减少裁切；不改造则依赖后端提供 3:4 缩略图或接受统一裁剪。

**AI 生成结果**：当前比例由用户选择的 `selectedAspectRatio`（1:1、4:3、16:9、9:16、3:4）决定，生成后统一放入 3:4 卡片会裁切非 3:4 的图。若需所见即所得，可对 AI 卡片按返回尺寸或生成时的比例做动态高度。

### 2.2 布局容错能力

| 场景 | 当前处理 | 建议 |
|------|----------|------|
| `cover`/`thumb` 缺失 | ✅ 占位图 | 保持 |
| `title` 缺失 | ✅ `'未命名模板'` | 保持 |
| `author` 缺失 | ✅ `'未知作者'` | 保持 |
| `views`/`likes` 缺失 | ✅ `\|\| 0` + formatNumber | 保持 |
| `price` 缺失 | 使用 `(item as any).price`，falsy 显示 Free | ✅ 已兼容 |
| 后端字段名不一致（如 `created_at`、`thumbnail_url`、`author_name`） | 部分用 `(item as any)`，未统一归一 | 建议接口层或列表层做 `normalizeTemplateItem` 映射为统一结构 |
| `id` 缺失 | 用作 `:key` 和 `openTemplate(item.id)`，缺失可能导致 key 重复或传参异常 | 建议列表归一时保证 id 存在或生成临时 id |

**小结**：**布局不会因单条数据缺字段而塌陷**；展示层面已有较多兜底。建议在接入更复杂后端时增加**数据归一层**，统一字段命名与缺省值，便于后续扩展（如多来源、多接口）。

### 2.3 视觉呈现效果

- **统一高度**：模板与 AI 卡片均为固定 3:4 封面，列表整齐。
- **多尺寸素材**：全部塞入 3:4 框，视觉一致；横图、竖图、方图会有不同程度裁切。
- **已有设计**：价格标签、悬停遮罩、圆角与阴影统一，体验一致。

若产品希望「不同形状有不同卡片高度」（如瀑布流或按比例变高），需扩展布局并利用接口已有的 `width`/`height`。

### 2.4 后端数据格式兼容性

- 模板列表已对接 `getTempList`，返回类型为 `IGetTempListData`，包含 `width`、`height`、`cover`、`thumb`、`title`。
- 当前 `author`、`price`、`views`、`likes` 在代码中为**模拟数据**（按 index 取模），实际接入时需改为后端字段或在新接口中返回；建议用 `normalizeTemplateItem(apiItem)` 将不同命名（如 `author_name`、`view_count`、`like_count`）映射到统一结构，模板中只消费归一后的字段，避免到处 `(item as any)`。

---

## 三、总体结论

| 评估项 | 结论 |
|--------|------|
| **不同形状素材** | **能保持可用**：固定 3:4 + cover 保证不错位；接口已有 width/height，可按需改为按条目的比例展示 |
| **布局容错** | **较好**：无图/无标题/无作者/无数值均有兜底；建议增加归一层以兼容多数据源与字段命名 |
| **视觉呈现** | **一致性好**：统一 3:4，适合海报类；若需保留原比例可做按比例展示或瀑布流 |
| **后端数据格式** | **部分已对接**：列表接口与类型已存在；author/price/views/likes 待与真实后端对齐并建议做归一 |

**综合**：在接入后端并上传**各种形状的真实素材**后，**当前 Index 内容区卡片布局可以继续使用**。建议：  
1）后端或 CDN 提供统一 3:4 缩略图，或前端用接口的 `width`/`height` 做**可选**的按比例展示；  
2）对列表数据做**字段归一与缺省值**，便于兼容多样化数据格式；  
3）AI 结果若需与生成比例一致，可单独对 AI 卡片做按比例或按生成参数展示。

---

## 四、建议改进（可选）

1. **数据层**  
   - 定义 `normalizeTemplateItem(apiItem): TemplateDisplayItem`，兼容 `cover`/`thumb`/`thumbnail`、`title`/`name`、`author`/`author_name`、`views`/`view_count`、`likes`/`like_count`、`price` 等，并保证 `id`、`title` 必有兜底。

2. **模板封面比例（可选）**  
   - 若后端返回 `width`、`height`，可为 `template-cover-wrapper` 设置 `padding-top: (height/width)*100%`（或 CSS 变量），实现按条目的比例展示，减少裁切；默认无宽高时仍用 3:4。

3. **AI 卡片比例（可选）**  
   - 若 AI 接口返回宽高或比例，可对 AI 卡片同样做动态比例，使生成结果与选择的比例一致。

4. **类型**  
   - 将「列表展示用」类型与 API 类型分离，展示层只依赖归一后的类型，减少 `(item as any)`。

以上改进可按需分步实施；当前布局在接入后端与多样形状素材后**仍能保持可用性**，主要增强点在于数据归一与可选的按比例展示。
