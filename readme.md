# Web3 Documentation Engineering Guide：从版本发布到可验证文档的实操流程

文档平台工程化升级的意义，不是把文档网站重新装修一遍，而是把 Developer Docs 打造成开发者生态的基础设施：它连接权威链上事实、正式软件版本、可运行的示例和收集真实的开发者指标，让文档能够持续证明“当前展示的内容确实可用”。
  * 对开发者来说，这是更可靠、更容易成功的构建入口；
  * 对DevRel团队来说，这是可维护、可观测、可持续发布的工程系统；
  * 对 AI Agent 来说，这是带有版本、来源和验证边界的可信知识接口。

为了方便解说，本文假设针对同时维护 SDK1、SDK2 和 CLI 的公链团队；三者独立发布，breaking release 不同步。目标不是一次建成复杂平台，而是保证：

> 开发者看到的页面、代码、组件版本、Example Repo 和网络事实，属于同一个可复现且已经验证的上下文。

## 整体架构

### Overview版:

~~~text
                                      ┌───────────────────────────────────────────┐
                                      │                 READERS                   │
                                      │                                           │
                                      │  🤖 AI Agents                             │
                                      │  👨‍💻 Developers / Validators              │
                                      │  👤 Common Users                          │
                                      │  🧠 DevRel Knowledge Base                │
                                      │                                           │
                                      └─────────────────────▲─────────────────────┘
                                                            │
                                                            │
                                      ┌─────────────────────┴─────────────────────┐
                                      │              DOCS PLATFORM               │
                                      │                                           │
                                      │  Version-aware      🤖 Agent-ready        │
                                      │  Executable         🔍 Observable         │
                                      │  Trustable          🔄 Verifiable        │
                                      │                                           │
                                      │  ┌─────────────────────────────────────┐  │
                                      │  │  Docusaurus / MDX / Search /        │  │
                                      │  │  Analytics / CI / Validation /       │  │
                                      │  │  Version & Compatibility UI         │  │
                                      │  └─────────────────────────────────────┘  │
                                      └─────────────────────▲─────────────────────┘
                                                            │
                                                            │
                                      ┌─────────────────────┴─────────────────────┐
                                      │             METADATA REGISTRY             │
                                      │                                           │
                                      │  Networks       Components / Versions     │
                                      │  Chain IDs      Compatibility Matrix      │
                                      │  RPC Endpoints  Contract Addresses        │
                                      │  Explorer URLs  SDK / CLI / Node Versions │
                                      │  API Schemas    Documentation Metadata    │
                                      │  Source Refs    Validation Rules          │
                                      └─────────────────────▲─────────────────────┘
                                                            │
                                                            │
                                      ┌─────────────────────┴─────────────────────┐
                                      │              SOURCE OF TRUTH              │
                                      │                                           │
                                      │  ⛓ Chain / Network State                 │
                                      │  🔎 Explorer                              │
                                      │  📜 Official Contracts / Registry        │
                                      │  📦 SDKs                                  │
                                      │  ⚙️ Node Binary / Configuration          │
                                      │  🌐 RPC / REST / GraphQL / gRPC APIs     │
                                      │  🖥 CLI Definitions                       │
                                      │  📐 Protocol Specifications              │
                                      │  🐙 Source Code / Schemas                │
                                      └───────────────────────────────────────────┘
~~~




### 细节版：

~~~text
┌──────────────────────────────────────────────────────────────┐
│ READERS / CONSUMERS                                          │
│ AI Agents · Developers / Validators · Users                  │
│ DevRel / Support Knowledge Base                              │
└──────────────────────────────▲───────────────────────────────┘
                               │ pages, code, context, search
┌──────────────────────────────┴───────────────────────────────┐
│                        DOCS PLATFORM                         │
│ Version-aware · Executable · Verifiable · Observable         │
│ Evidence-backed · Agent-ready                                │
│                                                              │
│ page source + Context + Validation Artifact                  │
│ Docusaurus / MDX / Search / GA4 / Version UI                 │
└──────────────────────────────▲───────────────────────────────┘
                               │ validated, versioned output
┌──────────────────────────────┴───────────────────────────────┐
│                      VALIDATION ARTIFACT                     │
│ status · digest · evidence · timestamp                       │
└──────────────────────────────▲───────────────────────────────┘
                               │ generated by CI
┌──────────────────────────────┴───────────────────────────────┐
│                       CI / VALIDATION                        │
│ Docusaurus build · Example execution · RPC / bytecode checks │
└──────────────────────────────▲───────────────────────────────┘
                               │ Docs Context + Registry + Example
┌──────────────────────────────┴───────────────────────────────┐
│                         DOCS CONTEXT                         │
│ Page Family · component tuple · Example@commit               │
│ Registry release · snippet manifest · digest                 │
└──────────────────────────────▲───────────────────────────────┘
                               │ facts, sources, release inputs
┌──────────────────────────────┴───────────────────────────────┐
│               REGISTRY + DOCS SOURCES / EXAMPLES             │
│ Registry: network · endpoints · contracts · compatibility    │
│ Docs: MDX · Reference · source refs · Example@commit         │
└──────────────────────────────▲───────────────────────────────┘
                               │
┌──────────────────────────────┴───────────────────────────────┐
│               SOURCE OF TRUTH + RELEASE INPUTS               │
│ Chain/network · contracts · RPC/Explorer · protocol specs    │
│ Published SDK/API/CLI/Node · schemas · Examples              │
└──────────────────────────────────────────────────────────────┘
~~~

图中的边界有三个要点：

- Metadata Registry 只维护公链及周边服务的可复用事实；它不决定某个页面使用哪一组 SDK 版本。
- Docs Context 才负责绑定 Page Family、组件版本 tuple、Example commit 和 Registry release。
- Validation Artifact 由 CI 生成，用来证明这组固定输入曾经通过检查；它不是新的事实来源。

因此，Docs Platform 不是简单地“读取 Registry 后渲染页面”，而是同时解析 Registry、Docs Context 和验证证据。只有身份匹配且验证通过的 Context，才能进入 stable/latest。读者行为和支持反馈再通过 GA4 等渠道回流，推动下一轮文档、产品和工程改进。


## Docs Platform Repo 目录

下面是一份帮助读者建立宏观认知的示意目录。它不要求所有项目完全照搬，但应该能看出：页面、示例、版本上下文、Registry 和验证流程属于同一个文档产品。

~~~text
cronos-docs/
├── docs/                              # 页面源文件
│   ├── sdk1/
│   │   ├── quickstarts/
│   │   ├── guides/
│   │   └── reference/
│   ├── sdk2/
│   │   ├── quickstarts/
│   │   ├── guides/
│   │   └── reference/
│   ├── cli/
│   │   ├── quickstarts/
│   │   ├── guides/
│   │   └── reference/
│   ├── combined/                      # SDK1 + SDK2 + CLI
│   │   ├── quickstarts/
│   │   └── guides/
│   └── resources/                     # 网络、合约、迁移和运维
│
├── examples/                          # 可运行的 Example Repo 或固定 checkout
│   ├── sdk1/
│   │   ├── read-balance/
│   │   └── deploy-contract/
│   ├── sdk2/
│   │   └── read-balance/
│   ├── cli/
│   │   └── deploy-contract/
│   └── combined/                      # 预先验证的组合式 Example
│       └── deploy-and-query/
│
├── docs-contexts/                     # 页面族与版本绑定
│   ├── sdk1/
│   ├── sdk2/
│   ├── cli/
│   └── combined/
│
├── registries/                        # 公链及周边服务事实
│   ├── networks.yaml
│   ├── contracts.yaml
│   ├── services.yaml
│   └── compatibility.yaml
│
├── schemas/                           # 元数据和构建输入的结构约束
│   ├── front-matter.schema.json
│   ├── docs-context.schema.json
│   ├── registry.schema.json
│   └── snippet-manifest.schema.json
│
├── scripts/                           # 构建和验证入口
│   ├── prepare-docs.ts                # 注入 Registry 和 Example 代码
│   ├── generate-reference.ts          # 生成 SDK / CLI / API Reference
│   ├── validate-registry.ts
│   └── run-examples.ts
│
├── src/                               # Docusaurus 自定义能力
│   ├── components/
│   │   ├── CodeFromExample/
│   │   ├── VersionSelector/
│   │   └── Analytics/
│   └── theme/
│
├── static/
│   ├── llm.txt                        # Agent 入口索引
│   └── llms-full.txt                  # 可选的完整内容索引
│
├── validation-artifacts/              # CI 生成的验证证据
│   ├── examples/
│   ├── registry/
│   └── builds/
│
├── .generated-docs/                   # 构建临时目录，不作为手工内容
├── docusaurus.config.ts
├── sidebars.ts
├── package.json
└── .github/workflows/docs-build.yml   # 发布触发和整体构建
~~~

读者可以用四个问题快速理解这个仓库：

- 去 `docs/` 看“用户最终阅读什么”；
- 去 `examples/` 看“页面中的代码从哪里来、能否运行”；
- 去 `docs-contexts/` 看“这个页面使用哪个版本组合”；
- 去 `registries/`、`validation-artifacts/` 和 workflow 看“事实从哪里来、如何被验证”。

如果 Example Repo 由独立 GitHub 仓库维护，`examples/` 也可以改成 manifest、submodule 或构建时 checkout 的目录；关键不是物理位置，而是每个 Example 必须固定到 commit，并由 Docs Context 明确引用。


## 一、先确定四类对象

开始写页面前，先把下面四类对象分开：

1. **Chain Registry**：网络、Chain ID、RPC、Explorer、Faucet、合约地址等公链及周边服务元数据。
2. **Page Family**：同一个开发者任务的一组版本页面，例如 SDK1 Quick Start 或 SDK1 + SDK2 + CLI 组合式 Quick Start。
3. **Example Repo**：可运行、可测试、可固定到 commit 的示例项目。
4. **Docs Context**：把一个页面版本、组件版本组合、Example commit 和 Registry release 绑定在一起的版本合同。

CI 生成的 **Validation Artifact** 只保存验证结果，不反过来修改 Registry，也不决定页面应该使用哪个版本。

## 二、先按开发者任务划分页面族

先用 Developer Journey 判断要优化哪一步。Developer Ecosystem Growth 的目标，是让更多合适的开发者发现生态、完成首次成功、长期使用，并最终贡献和倡导：

~~~text
{Awareness → Engagement}
            → {Onboarding → Activation → Adoption & Retention}
            → {Contribution → Advocacy}
~~~

文档只是这个跨职能闭环的一部分；Developer Education、Product Experience、Engineering Reliability、Security Readiness 和 Ecosystem Opportunities 都会影响 Builder 是否成功。下面的页面族应优先覆盖最重要、最容易卡住的任务。

先列出开发者要完成的任务：

- SDK1 独立 Quick Start；
- SDK2 独立 Quick Start；
- CLI 独立 Quick Start；
- SDK1、SDK2、CLI 组合式 Quick Start；
- 迁移、升级或节点运维任务。

每个任务就是一个候选 Page Family。每个 Page Family 都要明确：

- 目标读者；
- 前置条件；
- 成功结果；
- 失败时的恢复路径；
- 对应的 Example Repo；
- 验证命令和 owner。

第一阶段只选择一条高价值、可在本地验证的独立 Quick Start 作为 MVP。组合式 Quick Start 通常放到第二阶段，因为它需要先准备一组兼容版本和完整 Example。

## 三、建立最小 Registry

Registry 只维护跨页面复用的事实，不维护页面正文和测试结果。最小字段可以包括：

~~~yaml
schema_version: 1
release_id: chain-registry-2026.08
networks:
  example-testnet:
    chain_id: 12345
    rpc_url: https://rpc.testnet.example.org
    explorer_url: https://explorer.testnet.example.org
    status: active
contracts:
  example-token:
    network: example-testnet
    address: "0x..."
provenance:
  repository: github.com/example-org/chain-registry
  commit: abc123
  digest: sha256:...
~~~

Registry 每次发布都要有不可变的 release、commit 或 digest。构建时读取锁定的 Registry release，不直接读取 main。RPC、Explorer 和 bytecode 检查可以验证 Registry，但验证结果保存为 artifact。

## 四、为页面写 Front Matter，为版本写 Docs Context

Front Matter 描述页面意图和责任；Docs Context 描述页面这一次具体使用什么。

~~~yaml
---
id: sdk1-read-balance
title: Read an account balance
page_type: quickstart
audience: dapp-builder
journey_stage: activation
status: stable # 页面源意图，不代表 Context 已晋级
owner: devrel-sdk
context_ref: quickstarts/sdk1/read-balance@4.0.0
example_id: sdk1-read-balance
---
~~~

对应的 Docs Context 至少锁定：

~~~yaml
context_id: quickstarts/sdk1/read-balance@4.0.0
page_family: sdk1-read-balance
components:
  sdk1: 4.0.0
registry_ref:
  release_id: chain-registry-2026.08
  digest: sha256:...
example:
  repository: github.com/example-org/sdk1-examples
  commit: 9f1b9b0...
  snippet_manifest: docs/snippets.yaml
validation_profile: local-chain
~~~

Context 还应生成 `context_digest`。页面源中的 `status` 只表示编辑意图；页面能否成为 stable/latest，要看验证 artifact 和 promotion record。

## 五、让页面代码来自固定 Example

页面不要再手写一份可能过期的代码。Example Repo 用 manifest 登记可引用的片段，页面只引用片段名：

~~~mdx
<CodeFromExample snippet="get-balance" />
~~~

构建前置处理器按 Docs Context 完成以下工作：

1. checkout Context 指定的 Example commit；
2. 读取 snippet manifest；
3. 检查代码区域和语言；
4. 扫描敏感信息；
5. 把片段注入生成目录；
6. 再交给 Docusaurus 构建。

浏览器不需要运行时拉取代码。读者看到的代码，就是 CI 即将执行的代码。

## 六、处理独立版本和组合版本

独立页面只需要绑定一个组件版本，例如 SDK1 4.0.0 和对应 Example commit。

组合式页面必须绑定完整 tuple，例如：

~~~text
SDK1 4.0.0 + SDK2 1.8.3 + CLI 2.8.1
        ↓
组合 Example 的固定 commit
        ↓
完整执行验证
~~~

不能把三个组件各自的 latest 临时拼起来。某个组件发生 breaking release 时，如果组合 Example 尚未更新并通过验证，组合 Page Family 继续显示旧 latest。独立页面和组合页面可以在同一时间指向不同版本，这表示真实的兼容性状态。

版本切换也必须是原子的：页面正文、依赖版本、代码片段、Registry release 和验证结果一起切换。这样人和 Agent 才不会拿到混合版本的上下文。

## 七、发布时按这条顺序执行

### 1. 发布前准备

组件团队准备 SDK 或 CLI 的 breaking release 时，DevRel 提前：

- 更新受影响的独立 Example；
- 更新受影响的组合 Example；
- 创建新的 Docs Context；
- 写清组件 tuple、Registry ref、Example commit 和验证 profile。

如果正文没有变化，只需更新 Example、Context 和页面 wrapper；仍然必须重新验证。

### 2. 触发 Docs 构建

SDK1、SDK2 或 CLI 发布后，GitHub Actions 触发 Docs 的整体构建。构建至少包括：

- Markdown/MDX、链接和元数据检查；
- Registry Schema 和引用检查；
- Front Matter 与 Docs Context 解析；
- 从已发布 SDK、CLI 和 API 产物生成或校验 Reference；
- 纳入文档的各个 Example 编译和执行（至少包括受影响的 Example）；
- 代码片段提取；
- Docusaurus build。

验证必须使用页面实际引用的固定 Context，而不是仓库当前 main。

### 3. 生成证据并决定 latest

CI 生成绑定以下信息的 Validation Artifact：

- Context ID 和 context digest；
- 组件版本；
- Example commit；
- Registry release/digest；
- 执行命令、环境、结果和时间。

通过后生成版本页面、`doc-context.json` 和 promotion record，再把对应 Page Family 的 latest 指向新 Context。失败时保留旧 latest，并通知 owner；不能让未验证版本自动上线。

## 八、让文档同时服务人和 Agent

对人，页面要给出前置条件、命令、预期结果、常见失败和下一步。

对 Agent，构建产物还应提供：

- 页面 Front Matter；
- `doc-context.json`；
- 精确组件版本和 Example commit；
- Registry release/digest；
- 验证时间和结果；
- 相关 API Reference、迁移页和安全限制；
- 一个项目约定的 `llm.txt` 或 `llms.txt` 索引。

Agent 需要的是可组合、可追溯的上下文，而不是一页没有版本边界的长文章。

## 九、用 GA4 观察旅程，但不要把行为数据当成真相

GA4 用来观察开发者在哪里进入、阅读和卡住，建议先从少量事件开始：

- `page_view`；
- `search`；
- `code_copy`；
- `outbound_click`；
- `quickstart_start`；
- `quickstart_completion`；
- `help_or_error`。

这些事件可以帮助定位 Awareness、Engagement、Onboarding、Activation 和 Adoption & Retention 的摩擦。它们不能证明代码正确；代码是否正确仍由 Example/CI 的执行证据决定。Contribution 和 Advocacy 还需要结合 PR、Issue、社区参与和案例等生态数据。

## 十、最小落地顺序

按下面顺序实施，避免一开始建设过大的平台：

1. 选一条独立 Quick Start，写成功契约；
2. 建立最小 Registry；
3. 整理固定 commit 的 Example Repo；
4. 加入 Front Matter 和 Docs Context；
5. 让页面代码从 Example 注入；
6. 在 GitHub Actions 中执行 Example 并构建 Docusaurus；
7. 验证通过后再移动该 Page Family 的 latest；
8. 再扩展组合式 Quick Start、GA4、Agent 索引和测试网检查。

最终形成的闭环只有一句话：

~~~text
发布版本
  → 准备 Example 与 Docs Context
  → 用同一 Context 构建并执行
  → 生成验证证据
  → 发布版本页面
  → 通过 promotion 更新 latest
  → 用 GA4、支持反馈和 CI 失败继续改进
~~~
