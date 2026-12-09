# 开发与发布流程

本文件是贡献者与维护者的操作指南，记录 ADR 0010–0013 的决策。

## Git 工作流

- `main` 是唯一长期分支，始终可发布。
- 所有改动走短生命周期分支 + pull request。
- 分支名前缀：`feat/`、`fix/`、`docs/`、`chore/`、`ci/`、`release/`。
- 只允许 squash merge，合并后删除分支。
- 禁止直接 push、force push 与删除 `main`。
- 发布从 `main` 打 tag；不使用长期 `develop` 分支。
- 1.0 之后如需维护旧版本线，从对应 tag 创建 `release/x.y` 分支。

## Pull request

每个 pull request 必须：

- 使用 Conventional Commits 标题，因为 squash commit 会继承它
- 通过 `fmt`、`clippy`、`test`、`release-drift`、`docs`、`docs-links`、`deny`、`audit`、`msrv`、`pr-title`、`dco`
- 解决全部 review 会话
- 与 `main` 保持同步
- 每个 commit 带 DCO 签名（`git commit -s`）；release-plz 生成的 release PR 是唯一例外（见「发布流程」）

CodeQL 不是 required status check，而是由仓库 ruleset「CodeQL merge protection」参与合并判定：CodeQL 对 PR 的分析尚未完成、工具未配置，或 PR 引入 high 及以上安全告警时都会阻止合并（`alerts_threshold = none`、`security_alerts_threshold = high_or_higher`，target 为默认分支）。PR 告警属于 `refs/pull/<N>/merge` 分析，不带 `ref` 的查询不会显示它们；误报应在 Security 标签页 dismiss 并写明理由，但 dismiss 只改变告警状态，不会重跑已完成的分析，必须推送新提交或重新运行 CodeQL workflow，PR 检查才可能转绿。诊断与复核命令见 [solutions/ci/codeql-pr-alerts-live-on-merge-ref.md](solutions/ci/codeql-pr-alerts-live-on-merge-ref.md)。需要临时绕过时调整或停用该 ruleset，不要把 CodeQL 加进 required checks。

项目只有一位维护者时，所需批准数为 0，CI 是硬门槛。第二位维护者加入后批准数变为 1，由 CODEOWNERS 负责评审路由。

## 提交信息

使用英文 Conventional Commits：

```text
feat(config): add route validation
fix(sandbox): reject path traversal in ctx.file
docs: describe the release process
```

允许的类型：`feat`、`fix`、`docs`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`、`security`。

建议的 scope：`config`、`match`、`source`、`transform`、`response`、`sandbox`、`runtime-js`、`runtime-python`、`files`、`obs`、`dist`。

破坏性变更使用 `!` 或 `BREAKING CHANGE:` footer。

## 版本号

- 遵循 Semantic Versioning 2.0.0。
- tag 格式为 `vMAJOR.MINOR.PATCH`，例如 `v0.2.0`；**不使用 prerelease 后缀**（见下一条）。
- 版本号与 tag 都不带 `-alpha`/`-beta`/`-rc` 后缀：release-plz 的 tag 探测正则是 `^vX.Y.Z$`（上游硬编码的数字组），带后缀的 tag 它看不见，会让它永远认为仓库已是最新、再也不发版本 PR。pre-1.0 的不稳定语义由 `0.x` 版本、CHANGELOG 文字与 release notes 承担；代价是 cargo-dist 不会把这类 GitHub Release 自动标为 pre-release，需要该标记时应单独在 `release-extras` 里补一步（未做）。
- Cargo 包版本号不带 `v` 前缀。
- 版本号的唯一来源是 workspace 的 `Cargo.toml`。
- 预发布阶段用 `0.x` 版本加 CHANGELOG/release notes 文字表达，不再用版本后缀；`1.0.0` 仍是稳定分界。
- `0.x` minor 版本可以包含破坏性变更；`0.x` patch 版本必须向后兼容。
- `1.0.0` 要求 CLI、配置格式与 `ctx` API version 1 稳定。
- 不要在发布 tag 中使用 build metadata。

## 发布流程

发布由两条 GitHub Actions 工作流串联；版本号的唯一来源仍是 workspace 的 `Cargo.toml`：

1. 把已完成的改动合并进 `main`。这次 push 触发 `.github/workflows/release-plz.yml`。
2. `release-plz release` 根据 `release-plz.toml` 的 `git_only = true` 从 git tag 判断未发布版本；需要发布时创建 tag，并在同一 job 中用 `gh workflow run release.yml --ref "$tag" -f "tag=$tag"` 触发产物流水线。
3. `release-plz release-pr` 按 Conventional Commits 计算下一版本，打开或更新 release PR；PR 包含 `Cargo.toml` 与 `CHANGELOG.md` 改动。只有命中 `release_commits` 的提交才触发版本 PR（`feat`/`fix`/`perf`/`refactor`/`security`/`build`、任意 `deps` scope、任何带 `!` 的破坏性变更，或 release-plz 为仅锁文件依赖变化合成的那条 `chore: update Cargo.lock dependencies`）；`docs`/`ci`/`test`/`chore` 合并不单独发版，它们的条目随下一个真实版本进入 CHANGELOG。Dependabot 的 Cargo 根依赖与 Docker 基础镜像使用默认 `chore(deps)`，会触发 patch 发布，使依赖安全修复随二进制与容器镜像交付；仅传递依赖变化的锁文件更新也按依赖升级发版。GitHub Actions 使用 `ci(actions)`，research spike 使用 `chore(spike)`，二者不进入发布物，因此不触发发版。
4. 核对 release PR 的版本号、`CHANGELOG.md`、release notes 与 B 层文档的中文译本。release PR 的 commit 由 release-plz 生成、不含 `Signed-off-by`，`dco` 工作流因此对来自本仓库 `release-plz-*` 分支的 PR 跳过检查（跳过的 job 记为 success）；人类提交仍需 `git commit -s`。
5. 合并 release PR；下一次 `release-plz release` 会为合并后的版本创建 tag，并触发产物流水线。
6. `.github/workflows/release.yml` 由 `cargo-dist` 从 `dist-workspace.toml` 生成，只接受 `workflow_dispatch` 的 tag 输入；`.github/release-build-setup.yml` 会在构建前断言 ref 就是 `vMAJOR.MINOR.PATCH` 形式的输入 tag（正则仍接受旧式后缀，供历史 tag 使用），且 tag commit 可从 `origin/main` 到达，绝不直接发布 `main`。它构建 Linux x86_64、macOS arm64、Windows x86_64 的 `.tar.gz`/`.zip`、逐文件 `.sha256`、`sha256.sum`、源码归档与 `types/` 下声明的 apiVersion 类型定义，生成 GitHub artifact attestation；GitHub Release 以 draft 形式承载产物，直到发布闸门（第 7–8 步）通过才公开。
7. `release-extras` 作为 cargo-dist publish job 在公告前运行：创建 draft Release（标题与正文取自 plan manifest 的 `announcement_title` / `announcement_github_body`），从 workflow artifacts 读取 dist 产物，生成 CycloneDX SBOM、附加 `SHA256SUMS`、构建并推送 `ghcr.io/geeknonerd/stuntdouble:<tag>`（`linux/amd64` 与 `linux/arm64` 共用同一 tag 的镜像索引，arm64 由宿主平台 builder 交叉编译，见 `Dockerfile`）、断言该索引同时覆盖两个平台、附加镜像 digest，并用 `gh attestation verify` 验证 Linux 二进制与容器 attestation，最后断言“draft 上已附加的 extras 与 announce job 即将上传的 dist 产物”覆盖 manifest 声明的全部必需资产。GHCR tag 已存在时复用 digest，不覆盖、不重新生成 provenance，只验证已有 attestation；存在性检查无法确认时 fail closed。每个 Release 同时附加版本化 `stuntdouble-<version>-image.txt` 与固定名 `stuntdouble-image.txt`，内容都是该版本的 `name@sha256:...` 引用；固定名资产让 README 从 `releases/latest/download/stuntdouble-image.txt` 读取当前发布镜像，无需在每次发版后修改文档。
8. 断言全部通过后，生成工作流的 announce job 在同一个 bash 步中先上传 dist 产物、再去除 draft；该 job 仅在 `release-extras` 成功或（prerelease 场景的）跳过时运行，跳过时也会因缺少 draft 而安全失败。任何失败或取消都不会公开 Release。公开后用“发布验证”中的命令复核。

`v0.1.0-alpha.1` 这个旧 tag 对 release-plz 不可见，因此 `0.2.0` 是一次性的桥接版本：版本号与 CHANGELOG 段由人工在同一个 PR 里写好，合并后第 2 步建出 tag `v0.2.0` 并触发产物流水线（已完成）。此后 tag 形如 `v0.2.0` 能被正常识别，第 3 步恢复由 release-plz 打开版本 PR。

`release-extras` 失败或取消时，Release 仍停留在 draft，从未公开；修复后重跑 release workflow（`gh workflow run release.yml --ref <tag> -f tag=<tag>`）。若上一次运行已在 draft 上附加 extras 资产（SBOM、`SHA256SUMS`、镜像 digest）或在 announce 阶段部分上传 dist 产物，先删除该 draft（`gh release delete <tag> --yes`，tag 保留）再重跑：前者会被幂等检查复用、与新构建的 dist 产物混用，后者会让 upload 因资产重名失败。不得覆盖已公开 Release 的资产；发布后发现产物问题应发新的 patch 版本（本项目不使用 prerelease 版本，见「版本号」）。只有 crates.io 发布损坏时才用 `cargo yank`，绝不删除已发布的版本。

announce 的 upload 已成功、随后 undraft 报 `HTTP 403: Resource not accessible by integration`（URL 是 release PATCH 端点）时不属于上述协议：根因是 tag 提交与默认分支的 `.github/workflows/` 文件存在差异，`GITHUB_TOKEN` 拿不到 workflow 修改授权，删 draft 与重跑都会再次 403。处置：保留 draft，用带 workflow 修改授权的本地凭据执行 `gh release edit <tag> --draft=false` 公开，再按「发布验证」复核；诊断三步与发布窗口防复发见 [solutions/ci/undraft-403-when-tag-commit-differs-from-main-in-workflows.md](solutions/ci/undraft-403-when-tag-commit-differs-from-main-in-workflows.md)。

### 发布验证

```bash
# 默认验证最新一次发布；验证历史 tag 时覆盖此值。
tag=$(gh release view --repo geeknonerd/stuntdouble --json tagName --jq .tagName)
gh release view "$tag" --repo geeknonerd/stuntdouble
gh release download "$tag" --repo geeknonerd/stuntdouble --pattern '*x86_64-unknown-linux-gnu.tar.gz'
gh attestation verify stuntdouble-x86_64-unknown-linux-gnu.tar.gz --repo geeknonerd/stuntdouble
docker pull "ghcr.io/geeknonerd/stuntdouble:${tag}"
docker buildx imagetools inspect "ghcr.io/geeknonerd/stuntdouble:${tag}"
docker buildx imagetools inspect "ghcr.io/geeknonerd/stuntdouble:${tag}" --raw \
  | jq -r '[.manifests[]? | select(.platform.os == "linux") | .platform.architecture] | sort | unique | join(" ")'
# 期望输出：amd64 arm64
```

Release 页面必须列出 dist manifest 声明的全部产物（三个平台归档、逐文件 `.sha256`、`sha256.sum`、源码归档、`types/` 下每个受支持 `apiVersion` 的类型定义）加上 `SHA256SUMS`、`stuntdouble-<version>.cdx.json`、`stuntdouble-<version>-image.txt`（镜像 tag 与 digest）、`stuntdouble-image.txt`（指向当前发布镜像的稳定引用）以及 release notes。权威清单由 `.github/scripts/check-release-assets.sh` 从 dist manifest 的 `artifacts` 派生并声明 release-extras 自产资产；发布时由 `release-extras` 断言，新增类型定义或资产类别无需再改工作流内的清单。

镜像索引必须同时包含 `linux/amd64` 与 `linux/arm64`，`release-extras` 在公告前断言这一点；`v0.2.1` 及更早的 tag 是单平台镜像，重跑它们的 `release-extras` 会在该断言处失败，这是“不覆盖已有产物”的预期结果。

镜像由 `release-extras` 用 job 内 `GITHUB_TOKEN` 推送，因此按 GHCR 默认规则继承运行 workflow 的仓库的可见性与权限模型（公开仓库得到公开包），匿名 `docker pull` 无需登录即可用，也不需要人工确认或设置可见性；public 之后不能改回 private。只有改用 PAT 或 CLI 在 workflow 之外创建**新包名**时才会默认落成 private，那时才需要去 package settings 的 Danger Zone 改一次。依据与核实命令见 [solutions/ci/ghcr-package-visibility-follows-the-publishing-token.md](solutions/ci/ghcr-package-visibility-follows-the-publishing-token.md)。

### 失败路径演练

发布闸门的 fail-closed 行为由两种方式覆盖：

1. **结构检查**：`dist generate` 后确认生成的 `release.yml` 中 announce job 依赖 `custom-release-extras`，且其 `if` 要求该 job 为 `skipped` 或 `success`；`Create GitHub Release` 步骤先在同一个 bash 步中执行 `gh release upload "$TAG" artifacts/*`（前置 Cleanup 只删除 `artifacts/*-dist-manifest.json`）、后执行 `gh release edit --draft=false`，且该上传集合与 `release-extras` 断言中的 `find artifacts ... ! -name '*-dist-manifest.json'` 一致；plan job 的 `dist host --steps=create` 不创建 Release（cargo-dist 0.33 只刷新 manifest 的 hosting 元数据，见 ADR 0012）。升级 cargo-dist 后重做。
2. **取消演练**：在下一次真实发布（或结构性变更后的首跑）中，于 `release-extras` 运行期间取消 workflow run，断言 `gh release view <tag> --json isDraft --jq .isDraft` 仍为 `true`；随后重跑 release workflow 完成发布。演练只操作 draft，始终安全。

## 发布产物

每个 release 包含：

- GitHub 生成的源码归档
- Linux x86_64、macOS arm64、Windows x86_64 二进制
- `SHA256SUMS`
- GitHub artifact attestation
- SBOM（CycloneDX 或 SPDX）
- 容器镜像 `ghcr.io/geeknonerd/stuntdouble:<tag>`（`linux/amd64` 与 `linux/arm64`），并公布 digest
- GitHub Release notes
- 每个受支持 `apiVersion` 的 `ctx` API `.d.ts` 类型定义（源码：`types/ctx-api-v1.d.ts`）

只从 tag 构建产物，绝不发布从 `main` 构建的二进制。

签名从 GitHub artifact attestation 开始；只有出现离线验证需求时才引入 Sigstore/cosign。

## Rust 工具链与 MSRV

- `rust-toolchain.toml` 选择 `stable` channel 与所需组件，因此本地构建与 CI 始终使用最新 stable Rust（写作时为 1.98），不固定到某个较旧的版本。
- `Cargo.toml` 声明 `rust-version`，它是 MSRV 下限而不是构建所用工具链；任何不低于该下限的 stable 版本都受支持。
- CI 在 Linux 上用 stable 跑全部主门禁；`test-macos`（Apple Silicon）与 `test-windows`（x64）在各自平台上跑 `cargo test --workspace --all-features`，覆盖发布二进制的目标平台。`fmt`、`clippy` 与三个平台的 `test` job 还会对独立 crate `research/spikes/175-shared-state-ipc` 运行对应的格式、lint 或测试检查；该 crate 不加入 workspace，避免影响 release-plz 与 cargo-dist。另有一个 MSRV job 用精确的 `rust-version` 构建，用来捕捉误用新语言特性的情况。
- MSRV 是同时满足依赖树与安全门禁的最低版本，当前为 Rust 1.91（由 Boa 0.22 决定；clap 4.6 与 toml 1.x 要求 1.85）。
- 不得为了保留存在未修复公告的依赖、或依赖无人维护的 crate 而调低 MSRV。Boa 0.20 / 0.21 仍会引入已归档的 `paste` crate，并需要受 RUSTSEC-2026-0009 影响的 `time` 版本，因此这两条线的 `cargo deny check advisories` 会失败；即使 MSRV 更高，无公告的 Boa 版本仍然胜出。
- 提升 MSRV 的依赖升级必须在 PR 中说明代价，并同时更新 `Cargo.toml`、本文件与 `plans/product-definition.md`。
- 默认拒绝 `unsafe`。任何例外都需要注释说明其不变量。

## 本地检查

提交 pull request 前运行：

```bash
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo doc --no-deps
cargo deny check
cargo audit
```

非平凡逻辑需要一个最小可运行检查。沙箱、路径穿越与上传处理改动必须有回归测试。

## 依赖

- 优先标准库，其次平台能力，再次已有依赖。
- 新增依赖需要理由、维护状况检查与许可证检查。
- 不允许 GPL 与 AGPL 依赖。
- `cargo-deny` 检查许可证、来源、重复版本与公告。依赖图通过 `deny.toml` 的 `[graph] targets` 限定在发布目标（Linux x86_64、macOS arm64、Windows x86_64），因此不受支持平台的平台专属依赖不会导致许可证门禁失败。
- Dependabot 每周检查根 Cargo workspace、独立 spike crate 的 Cargo 清单、Docker 基础镜像与 GitHub Actions。
- 安全修复不得保留给付费层。

## 文档语言与双语结构

文档语言按读者分三层；完整决策见 [ADR 0013](../plans/adr/0013-documentation-language-and-bilingual-structure.md)。

| 层 | 范围 | 语言 |
| --- | --- | --- |
| A | `CONTRIBUTING.md`、`GOVERNANCE.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md`、`CHANGELOG.md`、`.github/`（模板、配置与 workflow） | 英文单语 |
| B | `README.md`、`docs/index.md`、`docs/guide/**`、`docs/contracts/**`、`demo/README.md` | 英文权威 + `.zh-CN.md` 译本 |
| C | `AGENTS.md`、`CONTEXT.md`、`plans/**`、`research/**`、`docs/development.md`、`docs/agents/**`、`docs/solutions/**` | 中文单语 |

**双语规则**

- 英文文件不带语言后缀，中文译本用 `.zh-CN.md` 后缀放在同一目录。
- 两页都在标题下方放一行语言切换：英文页 `**English** \| [中文](./x.zh-CN.md)`，中文页 `[English](./x.md) \| **中文**`；分隔竖线必须转义，否则 Jekyll/kramdown 会把该行渲染成表格。中文页另有一行“以英文版为准”的声明。
- 英文是唯一权威版本。中文译本允许滞后，但不得与英文矛盾。
- 外部贡献者只提交英文，不因缺少译本被阻塞合并；译本同步由维护者负责。
- 每次发布前核对 B 层中文译本（见发布流程）；补不上就删除对应中文页，不留过时译本。
- 出现第三种语言、B 层超过 10 篇、或引入站点生成器时，迁移到 `docs/<lang>/` 目录布局。
- 新增 B 层页面时，除两个双语文件本身，同一分支还要补齐索引面：根 `README.md` 与 `README.zh-CN.md`、`docs/README.md`、`docs/index.md` 与 `docs/index.zh-CN.md`，以及相邻指南的 `Next steps`/`下一步`。`docs-links` 只验证链接可达与首 8 行的双向语言切换，漏掉的索引它发现不了。

**中文写作约定**

- 领域术语使用 [CONTEXT.md](../CONTEXT.md) 的英文规范词，不造中文译名，也不使用 `_Avoid_` 列出的词。
- 文件名一律英文 kebab-case；标题与正文用中文。
- 错误码、配置键、CLI 参数、路径与代码保留原文（半角），中文正文使用全角标点。
- `docs/solutions/` 的 frontmatter（title、module、tags 等）是机器可读元数据，保留英文；正文用中文。
- 英文页不混入中文，例外只有语言切换链接与 `(Chinese)` 标注。

**校验**

`docs-links` CI 门槛做两件事：`lychee --offline` 检查全部 Markdown 的本地链接；脚本检查每个 `.zh-CN.md` 都有同名英文文件，且两页都含语言切换链接。外链与译文漂移不做自动检查。

本地预检：

```bash
lychee --offline --no-progress --exclude-path target --exclude-path .git './**/*.md'
```

其余约定：公开契约在 `docs/contracts/`；领域词汇在 `CONTEXT.md`，不含实现细节；难以逆转的决策写入 `plans/adr/`。

## 发布自动化配置

- `.github/workflows/ci.yml`：`fmt`、`clippy`、`test`、`test-macos`、`test-windows`、`release-drift`、`docs`、`docs-links`、`deny`、`audit`、`msrv` 十一个 job，全部 action 按 SHA 固定。`test-macos` 在 Apple Silicon runner 上、`test-windows` 在 x64 runner 上跑完整 workspace 测试与 shared-state spike 测试；其余门禁在 Linux 上运行。`release-drift` 通过仓库内 wrapper 安装 cargo-dist，执行 bootstrap 信任链检查，校验 `release.yml` 与配置一致，并拒绝手写 workflow 里 dist 托管 action 的 pin 漂移（见「dist 托管 action 的升级与对账」）。`audit` job 不再经第三方审查 action：直接跑固定版本的 `cargo-audit`，有漏洞即以非 0 退出使 job 失败，也不创建 issue；版本升级需人工改 workflow。原因、实测耗时、运行时核查方法与仍属外部的注解见 [solutions/ci/node20-deprecation-annotations-only-cover-node20-actions.md](solutions/ci/node20-deprecation-annotations-only-cover-node20-actions.md)。
- `.github/workflows/release-plz.yml`：release PR、tag 与 cargo-dist 触发。
- `.github/workflows/release.yml`：由 `dist-workspace.toml` 生成；改配置后运行 `dist generate`，不要手工编辑该文件。`pr-run-mode = "skip"` 使它只保留 `workflow_dispatch`，PR 不再触发 Release；`cargo-dist-url-override` 让 Release 通过 pinned bootstrap wrapper 安装 cargo-dist。Dependabot 通过 `exclude-paths` 跳过该文件。构建 job 的 `runs-on` 取自 `dist plan` 的 `artifacts_matrix`；`github-custom-runners` 把 `aarch64-apple-darwin` 固定到 `macos-latest`，因为 cargo-dist 0.33 默认的 `macos-14` 镜像已于 2026-11-02 退役（[actions/runner-images#13518](https://github.com/actions/runner-images/issues/13518)）。镜像退役或 brownout 表现为 macOS 构建 job 数秒内被取消、后续 job 级联 skip，修复方式始终是改 `dist-workspace.toml` 后重新 `dist generate`，而不是手改 workflow。
- `.github/workflows/release-extras.yml`：cargo-dist 的 publish job，负责创建 draft Release、SBOM、GHCR 镜像、digest，并在公告前验证二进制、容器与“将公开资产全集”。
- `.github/release-build-setup.yml`：cargo-dist 注入到每个构建 job 的步骤，拒绝非 tag 或其他 ref 的发布构建。
- `.github/workflows/codeql.yml`：Rust 高级代码扫描，在 `main`、pull request 与每周计划任务上运行；它不加入 required checks，改由 ruleset「CodeQL merge protection」参与合并判定（阈值与误报处置见「Pull request」）。
- 仓库必须允许 GitHub Actions 创建 pull request（Settings → Actions → General → Workflow permissions）。
- crates.io 发布默认关闭（`release-plz.toml` 的 `publish = false`）。启用时把 `publish` 改为 `true`，并在 `release-plz.yml` 的 release job 中提供 `CARGO_REGISTRY_TOKEN`。
- `RELEASE_PLZ_TOKEN`（推荐）：细粒度 PAT，权限为 `Contents: Read and write` 与 `Pull requests: Read and write`。它供 release-plz 创建 tag、分支和 release PR，使 PAT 创建的 release PR 自动触发 CI；PAT 不需要 `Actions: write`，触发 `release.yml` 使用 job 内 `GITHUB_TOKEN` 的 `actions: write`。
- `RELEASE_PLZ_TOKEN` 未配置或为空时，workflow 回退到 `GITHUB_TOKEN`：PR 仍会创建，但其 required checks 可能停在 `Expected` 等待人工批准；批准对应 run，或编辑 PR 触发 `edited` 事件，可恢复 `pr-title` 等检查。非空但失效的 token 仍会被选中，release-plz 直接失败，不会自动回退。
- 更新 PAT 后，用一次由该 PAT 发起的测试 PR 验证 `pull_request` workflows 会自动排队；不要只以 secret 名称存在作为验证。

注意：MSRV（`rust-version`）声明在 [Cargo.toml](../Cargo.toml)，必须等于依赖树中的最高要求；MSRV CI job 用精确的该版本构建并检查锁定的依赖图。

### dist 托管 action 的升级与对账

`release.yml` 由 cargo-dist 生成，其中 `actions/checkout`、`actions/upload-artifact`、`actions/download-artifact`、`actions/attest` 的 SHA 以 `dist-workspace.toml` 的 `[dist.github-action-commits]` 为唯一来源；`release-drift` 拒绝手写 workflow 与它之间的任何 pin 漂移。`dependabot.yml` 因此用 `exclude-paths` 跳过生成文件（`ignore` 会连这四个 action 的安全更新一起冻结），并把这四个 action 放进排在最前的 `dist-managed` group 单独开 PR——Dependabot 只把依赖归入第一个匹配的 group，所以它必须排在通配 group 之前。

处理 `dist-managed` 升级 PR：把新 SHA 写进 `[dist.github-action-commits]`，运行 `dist generate`，与升级一起提交，`release-drift` 转绿后合并。升级 `cargo-dist-version` 时还必须同步更新两个 wrapper 内嵌的版本与 installer SHA-256，以及 `.github/dist-bootstrap/cargo-dist-installer.sha256` 中对应版本的审计记录；`dist-workspace.toml` 仍是运行配置的版本来源，wrapper 用断言保证 pinned 版本没有漂移。

### cargo-dist 自举校验

`.github/dist-bootstrap/` 是仓库内 cargo-dist 的 bootstrap 入口。`release-drift` 与 Release 都使用 wrapper；Release 通过 `cargo-dist-url-override` 指向已进入 `main` 的 full commit pin：

- `cargo-dist-installer.sh` 与 `cargo-dist-installer.ps1` 内嵌目标版本和对应 installer 的 SHA-256，只从 `dist-workspace.toml` 读取 `cargo-dist-version` 做一致性断言；下载后按内嵌摘要校验，通过才执行。
- `cargo-dist-installer.sha256` 是审计来源，格式为 `version shell_sha256 powershell_sha256`；每个版本恰好一行。它不在 wrapper 运行期读取，避免 tag checkout 改变实际校验值。
- `--self-test`/`-SelfTest` 不联网，覆盖版本解析、重复版本、版本不匹配与摘要正反例；`--check`/`-Check` 实际下载并校验 installer，但不执行。`release-drift` 使用 shell wrapper 正常安装 cargo-dist。
- `.github/scripts/check-cargo-dist-bootstrap.sh` 统一解析 manifest、两个 wrapper 和 `dist-workspace.toml`，并检查 `pr-run-mode`、Release trigger、override pin、pin 中的文件内容与 `dist plan` 的 installer 路由。

首次启用或修改 bootstrap 内容必须分两阶段：

1. 先合并 wrapper、内嵌摘要、manifest、自检、CI 接入与 `pr-run-mode = "skip"`。合并后在 `main` 上记录 full commit SHA：

   ```bash
   git rev-parse main
   ```

2. 在后续 PR 设置：

   ```toml
   pr-run-mode = "skip"
   cargo-dist-url-override = "https://raw.githubusercontent.com/geeknonerd/stuntdouble/<40 位 full commit SHA>/.github/dist-bootstrap"
   ```

   然后运行 `dist generate`，提交生成结果。`cargo-dist-url-override` 不能指向当前 squash PR 自己的 commit；squash merge 后该 commit 不可依赖。第二阶段还必须让 checker 验证 pin 中的三个 bootstrap 文件与工作树一致；`dist generate --check` 仍负责生成文件漂移检查，不得启用 `allow-dirty = ["ci"]`。

升级 cargo-dist 时：

1. 从目标 tag 的 GitHub Release 获取 shell 与 PowerShell installer，独立核对 release 元数据并计算两个 SHA-256。
2. 在任何版本号切换之前，先把新版本摘要写入两个 wrapper 的内嵌常量并加入 `.github/dist-bootstrap/cargo-dist-installer.sha256`，运行 checker 后合并到 `main`。
3. 在后续 PR 更新 `cargo-dist-version`，把 override pin 更新到包含新 wrapper 的 `main` full commit，再运行 `dist generate`；checker 会拒绝版本、摘要或 pin 内容不一致。
4. 本地至少验证：

   ```bash
   sh .github/dist-bootstrap/cargo-dist-installer.sh --self-test
   sh .github/dist-bootstrap/cargo-dist-installer.sh --check
   ./.github/scripts/check-cargo-dist-bootstrap.sh
   dist generate --check
   dist plan --output-format=json | jq -r '.ci.github.artifacts_matrix.include[].install_dist.run'
   ```

   最后一条应只显示指向 `cargo-dist-url-override` 的 shell/PowerShell 命令。

`cargo-dist-url-override` 是上游的快速迭代配置，不是安全 API。完整性来自 full commit pin 固定的 wrapper 内嵌摘要与 manifest 审计；不得改成可移动 branch 名或短 SHA。若 override 被误删，checker 会明确警告 Release installer 仍在等待第二阶段。撤销条件见 [ADR 0018](../plans/adr/0018-cargo-dist-bootstrap-verification.md)。

### 已评估的后续硬化项

以下项目已评估，按记录的触发条件继续跟踪：

- [#44](https://github.com/geeknonerd/stuntdouble/issues/44) cargo-dist 权限与 installer 摘要：已按 [ADR 0018](../plans/adr/0018-cargo-dist-bootstrap-verification.md) 完成两阶段落地。第一阶段接入自包含 wrapper、摘要清单、CI checker 与 `pr-run-mode = "skip"`；第二阶段把 `cargo-dist-url-override` 指向 Phase 1 merge commit 并重新生成 `release.yml`。上游提供原生 per-job permissions 与 checksum-pinned installer 后重新评估是否撤销 override。

## 构建说明

Rust crate 采用 bin+lib 结构：`src/lib.rs` 定义 library，`src/main.rs` 从 `stuntdouble::{config,server}` 导入。该结构让 `cargo test --doc` 与 `cargo doc --no-deps` 能找到 library target。后续新增 crate 时保持这一模式，确保 CI 门禁不会因缺少 library target 而失败。

排障见 [solutions/ci/doctest-lib-target-required.md](solutions/ci/doctest-lib-target-required.md)。
