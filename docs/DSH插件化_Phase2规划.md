# DSH 插件化 Phase 2 规划

> 目标：在 DSH 里，让「新版导入」与「旧版导入」通过统一入口兼容共存。
> 状态：规划已评审，待实现（依赖 Phase 1 的 legacy 解析器）。

---

## 0. 背景与目标

Phase 1 交付 `@deepseek-ai/dsh-deepseek-chat-import-legacy`，把旧版 `conversations.json`（`mapping` 树）解析为 `SessionEvent[]` 并写入 DSH 会话。

Phase 2 在此基础上，让「新版导入」（`@deepseek-ai/dsh-deepseek-chat-import`，支持 `manifest.json` + `fragments`）与「旧版导入」**通过统一入口兼容共存**：用户上传任意版本 ZIP，自动识别并正确导入，无需自判版本。

## 1. 共存的核心问题

| 问题 | 说明 |
| :--- | :--- |
| ① 格式自动识别 | 区分新版 vs 旧版 ZIP |
| ② 统一入口 | 一个 upload route 路由到正确解析器 |
| ③ 数据一致性 | 两者写相同的 `SessionEvent`/`SessionPersistence`，天然共存 |

## 2. 格式识别方案

| 判断依据 | 判定 |
| :--- | :--- |
| ZIP 含 `manifest.json`（含 `export_format_version`） | 新版 |
| ZIP 含 `conversations.json`（无 `manifest`） | 旧版 |
| 两者皆无 | 报错「不支持的格式」 |

识别逻辑读 ZIP 条目列表即可（列出文件名，无需解压全部），与 deepseek-chat-manager 侧 `isLegacyArchive` 思路一致。

## 3. 架构方案（已确认）

**方案 A：统一入口 + 自动识别路由**，新建独立包 `deepseek-chat-import-router`（`@deepseek-ai/dsh-deepseek-chat-import-router`）。

- 一个 import 服务：`detect(file)` → 路由到「fragments 解析器」（新版）或「mapping 解析器」（旧版）。
- 用户无感知，体验最好。
- 不改造现有 `deepseek-chat-import`，职责清晰、与 Phase 1「独立包」思路一致。

## 4. 解析器抽象

```ts
interface ArchiveConverter {
  detect(file: File): 'v3' | 'legacy' | 'unknown'
  convert(file: File): ConvertedConversation[]  // { title, createdAt, events: SessionEvent[] }
}
```

- 新版 converter：包装现有 `deepseek-chat-import` 的 `convertConversation`；
- 旧版 converter：Phase 1 的 legacy 解析器（mapping 树 → SessionEvent）。

两者 `detect` 结果互补、互斥，保证一个 ZIP 只被一个解析器处理。

## 5. 工作分解（文件级）

| 步骤 | 内容 | 复用/新建 |
| :--- | :--- | :--- |
| 1 | 定义 `ArchiveConverter` 接口 + `detectArchiveType` | 新建 |
| 2 | legacy converter（复用 Phase 1 mapping 解析器） | 复用 Phase 1 |
| 3 | v3 converter（包装 deepseek-chat-import） | 复用现有 |
| 4 | 统一入口服务：detect → 路由 → 写 SessionPersistence | 新建 |
| 5 | 共存测试：新版 ZIP + 旧版 ZIP 同入口导入 | 新建 |

## 6. 与 Phase 1 的关系

Phase 1 交付 legacy 解析器（mapping → SessionEvent），是 Phase 2 的前置。Phase 2 叠加「识别 + 统一入口 + 共存」，可顺序实施或合并推进。

## 7. 里程碑

- **M1**：`detectArchiveType` 格式识别模块（两种 ZIP 对拍）。
- **M2**：统一入口 + 路由（一个 upload route 处理两种格式）。
- **M3**：共存测试（新/旧 ZIP 混传，数据层一致、互不干扰）。

## 8. 已确认决策

1. **入口形态**：统一入口 + 自动识别路由（方案 A）。
2. **包形态**：新建独立包 `deepseek-chat-import-router`（`@deepseek-ai/dsh-deepseek-chat-import-router`），不改造现有 `deepseek-chat-import`。

---

## 9. 实施细化（ArchiveConverter 抽象层）

> 调研日期：2026-11-21。按规划文档第 4 节的 `ArchiveConverter` 抽象层落地：每个格式一个 converter（策略），router 统一 detect → convert → 写入。

### 9.1 抽象层设计（策略模式）

```ts
/** 一种可识别的导出归档格式。 */
interface ArchiveConverter {
  /** 格式标识，用于日志与 result 溯源。 */
  readonly kind: 'v3' | 'legacy'
  /** 该 converter 是否匹配这份归档（读 ZIP 目录，不全量解压）。 */
  detect(bytes: Uint8Array): boolean
  /** 把归档转换为若干会话的种子日志（不含写入）。 */
  convert(bytes: Uint8Array, options: ConvertOptions, signal: AbortSignal): Promise<ConvertedConversation[]>
}
```

职责分层：

| 层 | 职责 |
| :--- | :--- |
| converter（v3 / legacy） | `detect`（格式识别）+ `convert`（转换，含该格式的图片处理） |
| router（统一入口服务） | detect 匹配 → `converter.convert` → 统一 `writeSession` 写入 → result |

`ConvertedConversation = { title, createdAt, events: SessionEvent[] }`：两包 `conversation.ts` 已有**完全一致**的返回类型，天然满足接口，无需改写。

### 9.2 ConvertOptions（converter 的注入）

```ts
interface ConvertOptions {
  readonly createId: () => string
  readonly maxTitleBytes: number
  /** 图片存储；仅 v3 converter 使用，legacy 忽略（图片降级元数据）。 */
  readonly attachments?: { saveImage(input: SaveImageAttachment): Promise<ImageAttachmentRef> }
  /** 单条目最大字节；仅 v3 converter 使用。 */
  readonly maxEntryBytes?: number
  readonly warn: (message: string) => void
}
```

### 9.3 两个 converter 实现

| converter | detect | convert |
| :--- | :--- | :--- |
| `v3-converter` | 含 `manifest.json` | 复用新版 `convertConversation` + 图片两趟逻辑（`storeImages` / `imagePlan` / `referencedImages`） |
| `legacy-converter` | 含 `conversations.json`（无 manifest） | 复用旧版 `parseLegacyArchive`（unzipSync → conversations.json）+ 旧版 `convertConversation` |

detect 互补互斥；同时含两者时 `manifest.json` 优先（v3 converter 排在前面）。

### 9.4 router 包结构（文件级）

```
packages/experimental/deepseek-chat-import-router/
├── package.json          # deps：新版包 + 旧版包（workspace:*）
├── tsconfig.json / tsconfig.host.json
└── src/
    ├── index.ts          # DeepseekChatImportRouterService（inject + route + writeSession）
    ├── protocol.ts       # UPLOAD_PATH = '/api/deepseek-chat-import-router/archive'
    ├── types.ts          # 统一 wire 类型 + RemoteErrorDetailsMap['deepseekChatImportRouter/owner-only']
    ├── converter.ts      # ArchiveConverter 接口 + ConvertOptions
    ├── v3-converter.ts   # 包装新版包
    ├── legacy-converter.ts  # 包装旧版包
    └── upload.ts         # createUploadRoute（照抄新版 upload.ts）
```

路由核心逻辑（伪码）：

```ts
const converter = converters.find(c => c.detect(request.archive))
if (converter === undefined) throw new ExportSourceError('unsupported-format', ...)
const conversations = await converter.convert(request.archive, options, signal)
for (const conv of conversations) await writeSession(deps, conv, workspace.path, signal)
```

`deps` 由 router 服务注入（`sessionPersistence` / `workspaceRegistry` / `createId` / `warn` 等），`convert` 只做转换、`writeSession` 统一写入。

### 9.5 关键成本：v3 converter 的图片逻辑

新版包的 `storeImages` / `imagePlan` / `referencedImages` 目前是 `importer.ts` 的**私有函数**，未导出。v3 converter 要复用图片两趟逻辑，两个选择：

- **复制**（推荐）：在 router 包的 `v3-converter.ts` 里复制这三段逻辑（约 150 行），复用新版导出的 `convertConversation`，保持「不改造新版包」约束。
- **改造新版导出**：把三段逻辑从 importer.ts 提取并 `export`，v3 converter 直接导入。违背「不改造现有 deepseek-chat-import」的既定决策。

legacy converter 无此成本（旧版无图片两趟，`parseLegacyArchive` + `convertConversation` 均已导出）。

### 9.6 里程碑细化

| 里程碑 | 内容 | 验证 |
| :--- | :--- | :--- |
| **M1** | `converter.ts` 接口 + 两个 converter 的 `detect` | 新版 ZIP / 旧版 ZIP / 非归档 三者对拍 |
| **M2** | 两个 converter 的 `convert` + `index.ts` 服务（writeSession + route） | 新/旧 ZIP 各自端到端写入，`tsc --build` |
| **M3** | 共存测试：同一 route 混传新/旧 ZIP，互不干扰 | imported/skipped 逐条对齐两个包各自结果 |

### 9.7 验证方式

- M1/M2 复用 Phase 1 的 `tsx`（esbuild paths）运行时验证 + `tsc --build` 类型检查。
- M3 用真实新版 ZIP 与真实旧版 ZIP（`deepseek_data-2025-09-09.zip`，186 会话）混传对拍。

---

## 10. 待确认决策

1. **v3 converter 图片逻辑**：复制到 router 包（约 150 行，推荐，不改新版包）vs 改造新版包导出 `storeImages` 等（违背「不改造」）。
2. **detect 归属**：`ArchiveConverter.detect(boolean)` + router 遍历匹配（本规划采用）vs 独立 `detectArchiveType` 三态函数。
3. **统一 result 类型命名**：router 定义独立 `DeepseekChatImportRouterResult`（推荐，wire 层独立）vs 复用新版 `DeepseekChatImportResult`。
4. **旧版图片**：维持现状（旧版图片仍降级元数据，不补 `attachments`，推荐，作为后续独立优化）。
