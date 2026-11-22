# 复核：deepseek-chat-manager 修复后验证

> 复核对象：`https://github.com/skyboyhjj/deepseek-chat-manager`，分支 `custom`，head `4e146ab9`（2026-11-20 08:37 UTC）
> 基线：`2fd80c03`（2026-11-20 03:52 UTC，即上一份读解的取样点）
> 上一份读解：`读解_DeepSeek对话导出管理器_源码与部署核验.md`
> 算据：`附录_DeepSeek对话导出管理器_修复后复验_算据脚本.md`
> 复核日期：2026-11-20

---

## §0 结论

上一份读解提的五类问题，作者都动了代码，且**改的是机制层，不是改文档话术**。逐项复验如下：

| 编号 | 原问题 | 修复方式 | 复验结果 |
| --- | --- | --- | --- |
| 1 | 安装要求 22.12+ 偏严、无 engines | 加 `engines`（20.19 及以上或 22.12 及以上）、`packageManager`、改名 | ✓ 通过，Node 20.20.2 实测可构建 |
| 2 | `build` 脚本是 cmd 写法，靠 CLI 默认值侥幸 | 改为 `--mode production`，配置改判 `argv.mode` | ✓ 通过，且污染环境下不再降级 |
| 3 | 旧版导入「同角色连发」静默丢整枝 | 同角色节点改为把片段合并进父消息、子节点续挂 | ✓ 通过，回答不再丢；带出一处文本粘连 |
| 4 | 品牌残留三处 | 包名、`<title>`、chunk 全局名 | ✓ 三处全清 |
| 5 | 文档与代码不一致 | 需求／设计升 v1.1、SEARCH 条目改写、tag_map 加「未落地」注、README 改 derived | ✓ 通过 |

一句话：**五处要害全部修好；另有两处由修复带出的新边界（等级低，已知即可）。**

---

## §1 复验对象与改动清单

三次提交、9 个文件：

```text
4e146ab9  docs: 同步 README Node 版本要求与 engines，补充 legacy 同角色连发说明
88eef052  fix:  修复核验报告要害问题（旧版导入丢消息、build 跨平台、版本约束、品牌残留、文档不一致）
a77d2feb  docs: 同步更新文档（旧版导入兼容、状态与待确认事项）
```

| 文件 | 增/删 | 关键改动 |
| --- | --- | --- |
| `package.json` | +7 / -3 | `name` → deepseek-chat-manager；新增 `engines` 与 `packageManager`；`build` 改 `--mode production` |
| `rspack.config.ts` | +6 / -2 | 删除 `NODE_ENV` 判定，改由 `defineConfig((env, argv) => …)` 读 `argv.mode` |
| `src/index.html` | +1 / -1 | `<title>` 改「DeepSeek 对话导出管理器」 |
| `src/services/chat/history/legacy.ts` | +24 / -4 | 同角色连发改为合并片段、子节点续挂父消息 |
| `docs/`（2 份） | +21 / -15 | 状态升 v1.1、需求开放问题改写为「已确认」表、SEARCH 条目改写、tag_map 加未落地注 |
| `src/services/chat/history/README.md` | +15 / -1 | 补 `legacy.ts` 职责行与合并说明 |
| `README.md` / `README.zh-CN.md` | +3 / -3 | Node 要求改「20.19+（或 22.12+）」；fork 措辞改「derived，独立仓库非 GitHub fork」 |

---

## §2 逐项复验

### 2.1 版本约束（原要害一）

`package.json` 现为：

```json
"engines": { "node": "^20.19.0 || >=22.12.0" },
"packageManager": "pnpm@9.15.9"
```

- README 两版同步改为「20.19+（或 22.12+）」，与依赖实际 `engines` 对齐。
- 实测：`/usr/bin/node`（v20.20.2）直接跑 rspack 构建成功（见附录输出第 [5] 组）。
- 提醒：pnpm 默认 `engine-strict=false`，`engines` 只是警告不是闸门；真要挡住需在 CI 里加 `--engine-strict`。这一步本次未实测（沙箱没有低于 20.19 的 Node）。

### 2.2 构建模式（原要害二）

脚本改为 `rspack build -c rspack.config.ts --mode production`，配置改为：

```ts
export default defineConfig((_env, argv) =>
  createConfig({ dev: (argv.mode ?? 'development') !== 'production' })
)
```

复验三组探针（附录第 [1]–[3] 组）：

| 调用 | `argv.mode` | 结果模式 |
| --- | --- | --- |
| `rspack build --mode production` | `"production"` | production |
| `rspack build`（不带 `--mode`） | 无该键 | development |
| `rspack serve` | 无该键 | development |

**关键回归**（这是上一轮最重的风险）：在环境里带 `NODE_ENV=development` 的情况下跑 `pnpm build`：

| 指标 | 基线（2fd80c03） | 现在（4e146ab9） |
| --- | --- | --- |
| 产物文件数 | 243 | 153 |
| 产物体积 | 22,194,893 字节 | 4,413,775 字节 |
| `.map` 文件 | 90 | 0 |
| 全部 JS 字符数 | 10,211,854 | 3,211,395 |
| `react-dom.development` 出现 | 3 次 | 0 次 |

结论：`NODE_ENV` 污染不再影响构建模式，**从「靠 CLI 默认值」变成了「由命令行参数决定」**，这是把隐式依赖改成了显式契约。

### 2.3 旧版导入（原要害三）

同一组样本重跑（脚本未改，只把仓库路径指向新代码）：

| 样本 | 基线结果 | 现在结果 |
| --- | --- | --- |
| A 规范链 USER → ASSISTANT(THINK+RESPONSE) → USER | 3 条消息 | 3 条消息（未倒退） |
| B 同角色连发 USER → USER → RESPONSE | **1 条**，回答丢失 | **2 条**，USER 合并两条 REQUEST，ASSISTANT「回答」保住 |
| C 四节点 USER → USER → ASSISTANT → USER | 会丢后三条 | 3 条，`current_message_id` 正确落在末条 |
| D 旧版 ZIP 端到端（3 会话） | 2 会话成功 | 3 会话全部成功，带结果的 TOOL_SEARCH 保留 1 条 |

修法是把「丢弃该节点」换成「把片段并进父消息、子节点续挂父消息」，`assigned` 映射到父 id，因此 `current_message_id` 的「沿最大子 id 走到末梢」依旧成立。

### 2.4 品牌残留（原 §5 第 3 条）

| 位置 | 基线 | 现在 |
| --- | --- | --- |
| `package.json` `name` | `chat-demo` | `deepseek-chat-manager` |
| `src/index.html` `<title>` | API 使用 demo | DeepSeek 对话导出管理器 |
| 产物 chunk 全局名 | `rspackChunkchat_demo` | `rspackChunkdeepseek_chat_manager` |

`dist/` 里 LICENSE 仍照常复制（1,065 字节，md5 与根目录一致）。

### 2.5 文档一致性（原 §5 第 1、2、4、6 条）

- 设计文档升 v1.1「已评审（已实施）」，`SEARCH` 条目从「直接丢弃」改为「chat-demo 侧映射为 `TOOL_SEARCH` 保留（见 legacy.ts）」——与代码一致了。
- `tag_map.json` 没有凭空造出来，而是加注「本章方案**未落地**，实际『主题标签』即『命中关键词』直出」。**这比硬造一个文件更诚实**：代码没做的，文档承认没做。
- 需求文档升 v1.1，把 8 条开放问题改成「已确认事项」表，逐条标注已实现／未实现（DOCX、PDF 标为未实现）。
- README 改「derived from the official chat-demo（an independent repository, not a GitHub fork）」，与 GitHub 上 `fork=false` 的元数据对齐。

---

## §3 修复带出的两处新边界

### 3.1 合并后的用户正文没有分隔符

`toLocal.ts` 第 42 行把一条消息里所有 REQUEST 片段直接 `join('')`。v3 格式里一条用户消息通常只有一个 REQUEST，所以这个假设一直没被碰到；现在 legacy 合并会造出两个 REQUEST，实测结果：

```text
USER 正文 = 「第一句第二句（补问）」
```

内容不丢，但两段补问连成一串，读起来是病句。改法一行：`join('\n')`，或在合并时插入一个分隔片段。等级低，属可读性问题。

### 3.2 不带 `--mode` 的裸 build 现在落到 development

旧版靠 `@rspack/cli` 对 build 子命令注入 `production`；新版改成读 `argv.mode`，而探针显示 `rspack build` 不带 `--mode` 时 `argv` 里**没有 `mode` 这个键**，于是 `?? 'development'` 生效，产出开发版。

- 影响面：`pnpm build` 已带 `--mode production`，正常路径无碍。
- 风险面：任何绕开 `pnpm run` 的调用（CI 里直接写 `rspack build -c rspack.config.ts`、编辑器插件、部署脚本）会静默拿到开发版。
- 更稳的写法：缺省时按子命令分流，例如把 `RSPACK_BUILD` 也算进去——`dev: (argv.mode ?? (process.env.RSPACK_BUILD ? 'production' : 'development')) !== 'production'`。

一句话：**默认值从「偏生产」翻成了「偏开发」**。方向反了，但因为官方脚本显式传参，实际风险不大。

---

## §4 仍未变的三项

| 项 | 现状 | 判断 |
| --- | --- | --- |
| CSV「主题标签」列内容 = 「命中关键词」列 | 仍是逐字相同 | 文档已承认未落地；若短期不做 tag_map，建议把该列删掉或改名，别让两列同名不同义 |
| 检索大小写敏感（`text.includes`） | 未改 | 属功能取舍：中文无碍，英文关键词 `deepseek` 不命中 `DeepSeek`。若要改，注意 `toLowerCase` 会改变命中串偏移 |
| UI 渲染、导入确认弹窗、`file://` 直接打开 | 未测（沙箱无浏览器） | 与上一轮相同的边界，不因本次改动而变化 |

---

## §5 复验方法与边界（必须写清楚的一段）

1. **依赖安装这一步本次没有取得新证据。** 在新目录从零 `pnpm install` 时，镜像持续 `ETIMEDOUT`（跑到 72/235 停下）。核对 `pnpm-lock.yaml` 的 md5 与基线**完全一致**（`ccbcbce369755160e4a1dcb986097923`），因此改用同一套已装好的 `node_modules` 复验。这在依赖树意义上是等价的（同一 lockfile），但「全新机器装一遍」本次没跑成功。
2. 静态检查与构建全部重跑：`pnpm type` exit 0、`pnpm lint` 0 警告 0 错误（127 文件、100 规则）、`pnpm build` 与「污染环境下的 `pnpm build`」各跑一次（各约 4 至 5 分钟）。
3. 解析与导入的行为验证，仍是把仓库源码用 rspack 打成 node bundle 后真跑，脚本与上一轮完全相同，只把 `import` 路径指向新目录——**同一把尺子量两次**，结论可比。
4. 未测项与上一轮相同：真实 API 对话（无 Key）、浏览器渲染、`file://` 打开。

---

## §6 可靠性总表

| 层 | 内容 | 标注 |
| --- | --- | --- |
| 改动事实 | 3 次提交、9 个文件、逐文件增删行 | ★ 严格（compare API） |
| 版本约束 | engines 文本、Node 20.20.2 实测构建 | ★ 严格 |
| 构建模式 | 三组 argv 探针；两种 `NODE_ENV` 下产物度量 | ★ 严格 |
| 旧版导入 | 四组样本真跑（规范／同角色／四节点／ZIP） | ★ 严格 |
| 品牌 | 包名、title、chunk 名、LICENSE | ★ 严格 |
| 文档一致 | 设计／需求／history README 逐条比对代码 | ★ 严格（文本对照） |
| 全新安装 | 本次未完成（网络超时），以同 lockfile 依赖替代 | 边界，已声明 |
| UI 与真实服务 | 未测 | 边界，同上一轮 |

---

## §7 给作者的三句话

1. 五处要害的修法都对得上「机制层」：版本约束进了 `package.json`、构建模式进了命令行参数、导入丢枝改成了合并——这些不是把文档改得好看，是把错的地方改对了。
2. 剩下两处是这次修复的余波，代价很小：合并正文加个换行、裸 build 的缺省值按子命令分流。
3. 可以顺手做的两件小事：CSV 那列「主题标签」要么删要么改名；`legacy.ts` 里那句「只保留从 root 可达、角色交替合法的节点」注释已经过时，现在会对同角色节点做合并。
