# Croxos Docs Revamp 背景：为什么我们需要 Documentation Engineering

Croxos Docs Revamp 最初并不是一个单纯的文档工具替换项目。

在 Croxos V2 升级期间，团队正在推进新的产品战略、品牌升级和官方网站建设，原有文档也计划统一迁移到新的官方站点。这次迁移给了我们一个重新审视文档体系的机会：我们真正需要的，究竟只是一个新的内容发布工具，还是一套能够长期支撑开发者体验的文档基础设施？

当时 Croxos 的文档主要托管在 GitBook。GitBook 能够满足基本的内容编写和发布需求，但对我们的下一阶段目标而言，存在两个明显限制：

- **成本**：GitBook 每年的费用约为 **** 美元；
- **可定制性**：我们难以深度控制页面能力、数据结构和开发者行为分析。

我们希望了解的不只是页面浏览量，还包括开发者搜索了什么、在哪一步退出、复制了哪些代码，以及哪些教程真正被完成。这些需求意味着，文档不能继续只是托管在第三方平台上的一组页面。我们需要掌握自己的 Docs Platform，并把它建设成一个可以验证、观测和持续优化的开发者产品。

随着项目展开，我发现真正需要解决的问题主要有以下四类。

## 问题一：Metadata 散落在不同页面中

一篇 Web3 文档往往会涉及大量事实和依赖信息，例如：

- Network 和 Chain ID；
- RPC、Explorer 和 Contract Address；
- Croxosd、CLI、SDK 和 Node.js 版本；
- 页面适用的受众和使用场景。

``` markdown
#### 频繁变动的元数据：
* Node Binary:(每月upgrade1、2次)
https://docs.cronos.com/for-node-hosts/cli
https://docs.cronos.com/cronos-chain-protocol/chain-details/parameters
https://docs.cronos.com/cronos-chain-protocol/common-ibc-commands
https://docs.cronos.com/for-node-hosts/running-nodes/cronos-mainnet#step-0-notes-on-network-upgrade
https://docs.cronos.com/for-node-hosts/running-nodes/set-up-a-local-devnet
* SnapShot: (每日发布)
https://docs.cronos.com/for-node-hosts/running-nodes/cronos-evm-snapshots/snapshot-downloader
https://snapshot.cronos.com/?network=mainnet&db=rocksdb&pruning=pruned
* SDK - API Reference:（不定时发布更新）
https://ai-agent-sdk-docs.crypto.com/crypto.com-ai-agent-sdk/quickstart
https://docs.cronos.com/for-dapp-developers/chain-integration
* Explorer API:（不定时发布更新）
https://explorer-api-doc.cronos.org/mainnet/
...

#### 低频变动的元数据：
Genesis Files:https://docs.cronos.com/cronos-chain-protocol/genesis_file
Network/Bridge RPC/API:
```


过去，这些信息大多直接写在不同的 Markdown 页面中。文档数量较少时，这种方式简单直接；随着页面和组件不断增加，DevRel 团队却需要反复手工维护同一批信息。

最终很容易出现典型的一致性问题：某个页面已经更新，另一个页面仍然保留旧值；某个版本发生变化，但相关教程没有及时同步；同一个 Contract Address 或 Chain ID 在不同页面中的表述不一致。

因此，我开始考虑把可复用的事实信息从 Markdown 正文中抽离出来，建立统一的 Metadata Registry：

```text
                  Metadata Registry
                          │
              ┌───────────┼───────────┐
              ↓           ↓           ↓
            Docs       Website      Tests
```

这样，Docs、Website 和自动化测试就可以从同一来源读取或校验这些信息。DevRel 不再需要在大量页面之间逐项复制和更新事实，CI 也能够自动发现失效的引用和不一致的数据。

在后续设计中，这个思路进一步拆分为两个边界清晰的部分：

- **Metadata Registry** 管理 Network、Chain ID、RPC、Contract Address 等跨页面复用的权威事实；
- **Docs Context** 声明某个页面所依赖的 Croxosd、CLI、SDK、Example commit 和 Registry release。

因此，**我要解决的不只是“如何写文档”，而是如何降低文档事实信息的维护成本和出错概率。**

## 问题二：文档中的实操案例经常过时

我在支持开发者的过程中反复看到同一个循环：

- Node Host 按照文档运行节点，但节点无法成功启动；
- 开发者按照文档安装 SDK，却发现页面中的 SDK 版本已经不再适用；
- 文档中的 RPC、API 或 CLI 参数已经发生变化；
- 开发者最终来到 Discord，再由 DevRel 重复定位和回答同一类问题。

这让我意识到，增加 FAQ 并没有真正解决问题。FAQ 只是在问题发生以后缩短答复时间，并没有消除问题产生的原因。

真正的问题是：文档描述了一条“成功路径”，但这条路径并没有被系统持续地执行和验证。

例如，Node Host 文档中可能包含一条 `Croxosd` 启动命令。过去，我们只能确认这条命令曾经运行成功；一旦 Croxosd 升级，原有参数、配置或依赖发生变化，这条命令就可能失效，而团队往往要等到开发者实际踩坑后才会发现。

因此，我希望把关键实操文档逐步变成 **Executable Documentation**。命令不只是展示在 Markdown 中，还要由 CI 在干净环境中真实执行。例如：

1. 安装文档声明的 Croxosd 版本；
2. 执行页面中的启动命令；
3. 检查节点是否成功启动；
4. 检查健康状态和 Peer 连接；
5. 确认区块高度是否正常增长。

如果测试失败，团队应该在开发者遇到问题之前收到反馈。

换句话说，**过去是开发者帮助我们发现 Docs 已经失效；我希望以后由自动化测试先帮助我们发现。**

### 不把整套 Docs 绑定到单一版本

Croxos 生态包含 Croxosd、CLI、多个 SDK 和 API，它们的发布节奏并不一致。简单地给整套文档设置一个统一版本，无法准确表达真实的兼容关系。

我更倾向于让每个页面声明自己的依赖：

```text
Croxosd  → 5.2.0
CLI      → 2.7.1
SDK      → 3.4.0
```

在此基础上，再维护这些组件之间的 Compatibility Matrix。这样，我们不仅知道“这个页面使用了哪些版本”，还知道“这一组版本组合是否经过真实验证”。

当某个 SDK 发布 Breaking Change 时，系统就可以找出所有依赖它的 Examples 和 Docs，重新执行相关测试，而不是等到开发者报错后才开始排查。

## 问题三：我们需要观察 Developer Journey

除了提高文档的可靠性，我还希望知道开发者究竟在哪里遇到了困难。

传统的 Page View 只能说明某个页面被访问过，却无法告诉我们开发者是否找到了答案、是否完成了任务。因此，新的 Docs Platform 需要加入更细粒度的 Analytics Tracking，例如：

- 开发者搜索了什么；
- 搜索后是否找到并打开了结果；
- 是否开始 Quickstart；
- 哪个步骤出现了大量流失；
- 哪些代码片段被复制；
- 哪些页面访问量很高，但同时产生了大量 Support Questions；
- 哪些教程真正完成了预期任务。

这些数据不是用来证明代码正确，而是用来定位 Developer Journey 中的摩擦。代码和命令是否可用，需要由 Executable Documentation 验证；开发者是否容易理解、是否能够顺利完成任务，则需要结合行为数据和支持反馈判断。

当这两类信号结合起来，Docs 就不再只是一个内容网站，而是一个可以被观察、衡量和持续优化的 Developer Experience 产品。

## 问题四：Docs 的读者不再只有人类

在设计新平台时，我也开始考虑另一个变化：未来 Docs 的读者可能不只是人类。

开发者越来越多地使用 AI Coding Agent。如果一个 Agent 要帮助开发者在 Croxos 上部署 Contract，它需要知道的不只是“这篇文章讲了什么”，还需要准确获得：

- 当前页面对应哪个版本；
- 应该使用哪个 SDK；
- 操作针对哪个 Network；
- RPC 和 Contract Address 是什么；
- 执行前置条件有哪些；
- 哪个 Example 已经通过验证；
- Example、组件版本和页面之间是什么对应关系。

这些信息如果只隐藏在自然语言段落中，Agent 很难稳定地提取、判断和组合。因此，Docs 的底层结构必须提供机器可读、可追溯且可验证的 Metadata。

人类需要容易阅读和理解的文档；Agent 需要结构化、准确并且具有明确版本边界的上下文。两者并不冲突：同一套权威事实和验证证据，可以同时生成面向人的页面和面向 Agent 的接口。
