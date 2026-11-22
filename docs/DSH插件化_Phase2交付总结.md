# DSH 插件化 Phase 2 交付总结

> 交付日期：2026-11-21
> 对应规划：[DSH插件化_Phase2规划.md](./DSH插件化_Phase2规划.md)
> 仓库：`skyboyhjj/deepseek-harness`（fork 自 `deepseek-ai/deepseek-harness`），`custom` 分支

## 1. 交付目标

新建独立包 `@deepseek-ai/dsh-deepseek-chat-import-router`，让「新版导入」（`deepseek-chat-import`，v3 ZIP 格式，含 `manifest.json`）与「旧版导入」（`deepseek-chat-import-legacy`，Phase 1 已交付，旧 ZIP 含 `conversations.json`）通过统一入口共存，由 router 按归档内容自动识别格式并分派到对应 converter。

## 2. 里程碑完成情况

| 里程碑 | 内容 | 状态 |
|---|---|---|
| M1 | `converter.ts` 抽象层（`ArchiveConverter` + `ConvertOptions`）+ 两个 converter 的 `detect` | 完成 |
| M2 | 两个 converter 的 `convert` + `index.ts` 服务（`writeSession` + upload route）+ `protocol/types/upload` | 完成 |
| M3 | 共存测试：同一 route 混传新/旧 ZIP | 完成 |

## 3. 关键设计决策

以下 4 项均按规划推荐方案落地：

1. **v3 图片逻辑复制到 router 包、不改造新版包** —— 保持新版包零改动。
2. **格式检测归 `ArchiveConverter.detect(bytes): boolean`** —— router 按优先级遍历 converters 匹配。
3. **result 类型用 router 独立 `DeepseekChatImportRouterResult`** —— 不复用两包的 result 类型。
4. **旧版图片维持降级** —— 不补 `attachments`，图片降级为合成文件卡片。

## 4. 交付物清单

新包 `packages/experimental/deepseek-chat-import-router/`（11 个文件）：

| 文件 | 职责 |
|---|---|
| `src/converter.ts` | `ArchiveConverter` / `ConvertOptions` / `ConvertResult` / `ConvertSkip` / `ConvertedConversation` 抽象 |
| `src/v3-converter.ts` | 新版 v3 归档 converter：`detect` + `convert`（含图片两趟逻辑） |
| `src/legacy-converter.ts` | 旧版 legacy 归档 converter：`detect` + `convert`（图片降级） |
| `src/protocol.ts` | 统一入口 `UPLOAD_PATH = '/api/deepseek-chat-import-router/archive'` |
| `src/types.ts` | router 独立 wire 类型 + `ExportSourceError` + `FailureReason`（两包并集 + `unsupported-format`） |
| `src/upload.ts` | `createUploadRoute`（NDJSON 流式上传，`readBounded` / `importStream`） |
| `src/index.ts` | `DeepseekChatImportRouterService`：detect → convert → 逐条 `writeSession` → Result |
| `tsconfig.json` / `tsconfig.host.json` | 编译配置与 project references |
| `package.json` | 包元信息、deps（两包 + fflate）、peer/devDeps |
| `tests/coexistence.host.spec.ts` | M3 共存测试 |

## 5. 技术要点与踩坑

- **子路径导入复用源码**：新版包 `index.ts` 不导出 `convertConversation` / `openExportArchive`，故 v3 converter 通过子路径导入 `@deepseek-ai/dsh-deepseek-chat-import/src/*` 复用；legacy 同理复用 `parseLegacyArchive` / `convertConversation`。
- **运行时 bare import 踩坑（已修复）**：legacy 起初用 bare import `@deepseek-ai/dsh-deepseek-chat-import-legacy`，tsc 阶段靠 `lib/types` 通过、运行阶段却解析到未构建的 `lib/index.js` 而崩溃。改为子路径导入后运行正常。
- **tsconfig 别名冗余（提交时排除）**：曾手写 `tsconfig.base.json` 的 `src/*` 别名，验证后发现各包 `package.json` 已有 `"./src/*"` exports 可直接解析子路径导入，去掉别名后 `tsc --build` 仍通过；且该仓库 tsconfig paths 由 `gen-tsconfig-paths` 自动维护，手写会与 `verify-tsconfig-paths` 冲突，故未纳入提交。

## 6. 验证结果

| 验证项 | 结果 |
|---|---|
| `tsc --build`（router 包） | 0 错误 |
| 真实 v3 ZIP convert（`deepseek_data-v3.zip`） | 493 会话全部转换，0 跳过 |
| 真实 legacy ZIP convert（`deepseek_data-2025-09-09.zip`） | 186 会话全部转换，0 跳过 |
| 共存测试（vitest，真实 JSONL 持久化 + Workspace 全栈） | 2 passed，0 failed |

共存测试覆盖：同一 route 依次 POST v3 与 legacy 归档，各自正确识别并写入 2 个 Session（标题集合 `['legacy one','legacy two','v3 one','v3 two']` 证明格式路由正确）；非归档字节返回 `unsupported-format` 且无落库。

## 7. Git 记录

- commit：`99e5a4cf feat(deepseek-chat-import-router): 新增统一导入路由插件，v3 与 legacy 并存`
- 变更：12 files changed, 1455 insertions(+)（新包 11 文件 + `pnpm-lock.yaml`）
- 已推送：`custom -> origin/custom`（`e5cc17d6..99e5a4cf`）

## 8. 后续建议

- **图片逻辑双份维护**：v3 图片两趟逻辑同时存在于 router 包与新版包，后续新版包 `importer.ts` 图片逻辑变更需同步 router 的 `v3-converter.ts`。
- **前端统一入口**：本次仅交付 host 端统一 route，未做 client 端 UI 统一；新版包已有 `client/ImportSessions.tsx`，如需前端也走统一入口可另行规划。
- **tsconfig paths 勿手写**：新增子路径别名应通过 `gen-tsconfig-paths` 生成，避免与自动维护机制冲突。
