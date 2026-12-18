# LuoShift roadmap · 络枢开源路线图

**Use Wi-Fi for internet and Ethernet for a private host. See what would change, keep your existing VPN and undo only what LuoShift changed.**

**让 Wi-Fi 上网、有线访问办公主机。切换前看得懂，切换时保留已有 VPN，离开时只撤销络枢管理的改动。**

[Mac preview · Mac 预览版](https://github.com/zcofl/LuoShift/releases) · [Windows source · Windows 源码](https://github.com/zcofl/LuoShift/tree/main/apps/windows) · [Contribute · 参与开发](https://github.com/zcofl/LuoShift/blob/main/CONTRIBUTING.md)

## Start here · 从这里参与

| You have · 你可以提供 | First step · 现在可以做什么 |
| --- | --- |
| A real setup · 实际使用经验 | [Report one observation · 提交一次观察](https://github.com/zcofl/LuoShift/issues/new?template=compatibility.yml). Preview alone counts. Mark the rest untested. 只看过预览也有价值，其余步骤写未测。 |
| Language skills · 语言能力 | [#3](https://github.com/zcofl/LuoShift/issues/3) Pick one of 简体中文、繁體中文、日本語. Compare closing, quitting and recovery with the Mac interface. 英文已合并，可任选一种语言校对。 |
| Rust · Rust 开发 | [#2](https://github.com/zcofl/LuoShift/issues/2) Test extreme switch inputs. 用边界值测试共享策略，无需更改系统网络。 |
| Python & CI · 自动化检查 | [#7](https://github.com/zcofl/LuoShift/issues/7) Run the shared contract checks on pull requests. 为共享用例添加 Linux 自动检查。 |
| Writing · 技术写作 | [#8](https://github.com/zcofl/LuoShift/issues/8) Help people report a preview without applying a switch. 写一份只预览、不切换的反馈示例。 |
| A recurring problem · 反复出现的困扰 | [Discuss the workflow · 讨论场景](https://github.com/zcofl/LuoShift/discussions/6). What were you doing, what did you expect and how did you recover? 说明目标、预期和恢复方式即可。 |

Check recent comments before starting. Comment with the part you want to work on. Small fixes can go straight to a PR. Discuss changes to privileges, stored settings, recovery or public interfaces first. Reports in English, 简体中文, 繁體中文 and 日本語 are welcome.

认领前先看最近留言，说明自己准备处理哪一部分。小修复可直接提 PR。涉及权限、存储、恢复语义或公共接口的修改，先讨论再编码。

## Milestones · 版本目标

Pick one small task above, or help review one of the outcomes below. 按兴趣选择一项小任务，也可只参与某个场景的设计或验证。

| [Milestone · 里程碑](https://github.com/zcofl/LuoShift/milestones) | Evidence needed · 如何参与验收 |
| --- | --- |
| [0.5.x · Reliability & recovery](https://github.com/zcofl/LuoShift/milestone/1) | [#9](https://github.com/zcofl/LuoShift/issues/9) Review a simulated interruption or a previous recovery result. 核对中断、取消与恢复。 |
| [0.6 · Network diagnostics](https://github.com/zcofl/LuoShift/milestone/2) | [#10](https://github.com/zcofl/LuoShift/issues/10) Describe what a route preview must explain. 提供一个线路难以判断的场景。 |
| [0.7 · VPN & proxy compatibility](https://github.com/zcofl/LuoShift/milestone/3) | [Report format and scenario template](docs/community-testing.md). 按客户端版本记录已观察和未测行为，或贡献场景说明。 |
| [0.8 · Windows public preview](https://github.com/zcofl/LuoShift/milestone/4) | [#11](https://github.com/zcofl/LuoShift/issues/11) Review the isolated Windows 11 test plan. 核验账号归属、恢复与安装周期。 |

## Now · 当前优先

| Outcome · 用户结果 | Evidence for completion · 验收依据 |
| --- | --- |
| Safe preview and recovery on Mac · Mac 预览和恢复 | Simulated cancellation, denial and interruption leave no untracked changes. Quit preserves the current VPN. 取消、授权拒绝、中断后均能核对改动。退出保留 VPN，独立恢复可处理残留。 |
| First office profile · 第一次配置工位 | With a fictional host and gateway, a new user can explain what will change and cancel without writes. 用虚构目标和网关完成预览，能说清将改什么，取消后无写入。 |
| Compatibility evidence · 兼容性证据 | Record observation, control, service check and recovery separately for a specific version. 识别、控制、服务检测和恢复分别记录，未知就写未测。 |

## Next · 下一步

- **Explain a destination · 解释访问路径。** Distinguish DNS answers, OS route selection and actual service reachability. Flag unknown proxy or tunnel paths. 分开展示解析、系统选路和服务可用性。代理或隧道后的实际路径无法确定时明确说明。
- **Windows 11 x64 preview · Windows 可安装预览。** Validate user identity when elevating, cancellation, upgrade and recovery on a test machine. Write nothing if the target account is uncertain. 在测试机核对账号归属、拒绝授权、升级、恢复及卸载。不能确认目标账号时停止写入。
- **Shared decisions · 共享逻辑。** Introduce synthetic fixtures before moving another decision into Rust. Keep OS permissions and execution native. 新增共享决策先写跨平台样例，系统权限与执行留给各平台。

## Later · 待验证

Profile suggestions, subnet routes and portable profiles need concrete use cases, conflict handling and a rollback design. Suggestions must be distinguishable from actions. 场景推荐、网段路由和配置迁移需要有真实场景、冲突处理与回退设计。推荐场景不会直接触发切换。

## Merged contributions · 已合并的贡献

- [#4](https://github.com/zcofl/LuoShift/pull/4) English guide to closing, quitting and restoring on Mac · Mac 退出与恢复英文说明。
- [#5](https://github.com/zcofl/LuoShift/pull/5) Coverage of all eight recovery input combinations · 恢复用例组合完整性检查。

## Decisions and releases · 决策与发布

[Issues](https://github.com/zcofl/LuoShift/issues) track accepted work. [Discussions](https://github.com/zcofl/LuoShift/discussions/6) collect alternatives. Maintainers explain decisions, review changes and verify releases independently on each platform. Items are priorities, not release dates. A merged PR may still be unreleased.

Issue 记录已接受的工作，Discussions 比较方案。维护者公开取舍依据，负责审查和分平台发布验收。这里列出优先级，不承诺日期。代码合并和正式发布分别记录。

Share fictional examples only. Never post credentials, real endpoints, raw logs or profiles. Do not interrupt a live network to reproduce a problem. 请勿公开凭据、内网地址、原始日志或配置，不要为反馈重现真实断网。[Report vulnerabilities privately · 私下报告漏洞](https://github.com/zcofl/LuoShift/security/advisories/new)
