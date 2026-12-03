# npm-ports 命令行工具

`npm-ports` 命令行工具用于创建、编辑、构建、检查、打包和滚动更新 NPMBUILD port。

## 安装与 port 参数

在仓库根目录执行：

```sh
export PATH="$PWD/cli:$PATH"
```

完成后使用 `npm-ports <command>`。`<port>` 可以是发布短名、带版本线的短名或完整 port 目录，例如：

```sh
npm-ports info parcel-watcher
npm-ports info lightningcss@1.32
npm-ports info ports/p/parcel-watcher
```

## 创建和编辑配方

```sh
npm-ports create <upstream> [--set-name <port>] [--set-version <version>] [--no-fetch]
npm-ports edit <port>
```

`npm-ports create` 接受 npm 上游包名，例如 `is-number` 或 `@parcel/watcher`：

- 默认查询 registry，取得最新版本和 tarball，并下载计算 SHA-256。
- `--set-name` 覆盖默认发布短名。scoped 上游默认按 `scope/name` → `scope-name` 扁平化。
- `--set-version` 指定上游版本，而不是默认的最新版本。
- `--no-fetch` 不访问 registry，未确定的版本和 SHA-256 留待手工填写。
- 生成 `ports/<首字母>/<port>/NPMBUILD` 和最小 `test.mjs`，已有 port 不会被覆盖。
- 骨架包含下载校验、解包、基础发布短名改写以及安装后的包名和版本检查。移植补丁、实际构建逻辑和真实功能测试需要继续完善。

`npm-ports create` 和 `npm-ports edit` 都会打开 NPMBUILD。编辑器依次取 `VISUAL`、`EDITOR`，未设置时使用 vim。`npm-ports edit` 一次只接受一个 port，可直接使用版本线短名定位目标配方。

## 查询与静态检查

```sh
npm-ports list
npm-ports info <port|--all> [--json]
npm-ports lint [port|--all]
```

`npm-ports list` 列出全部 port。`npm-ports info` 查看上游、版本、dist-tag 和产物。

`npm-ports lint` 检查元数据、首字母目录、发布短名冲突、产物路径、Bash 语法、孤立 patch、遗留 publish.sh、旧元数据别名、版本字面量、重复全局声明、重复 SHA-256、readelf、签名逻辑、连续空行和构建内直接发布等现行规则。`npm-ports lint` 不能替代真实构建，也不能证明上游 patch 仍然兼容。

## 构建、测试与打包

```sh
npm-ports clean <port>
npm-ports prepare <port>
npm-ports build <port>
npm-ports package <port>
npm-ports test <port> [--no-build]
npm-ports pack <port> [--no-build]
```

`npm-ports clean` 一次接受一个 port，删除主包和独立槽位的 `build/` 以及 `artifacts/`，保留下载缓存和全部源文件。需要全新构建时先执行 clean，不要手动猜测和删除各配方的输出目录。

构建命令按 `prepare() → build() → package() → normalize` 的顺序自动执行到对应阶段：

- `npm-ports prepare`：执行 `prepare()`。
- `npm-ports build`：自动执行 `prepare()` 和 `build()`。
- `npm-ports package`：再执行 `package()` 和其中的产物断言，随后统一注入全部发布包的名称、repository、最终发布版本和同 port 槽位引用。
- `npm-ports test`：打包并通过临时 registry 安装，在当前平台执行 port 的 `test.mjs`。`--no-build` 复用已有 artifacts。
- `npm-ports pack`：执行完整构建生命周期，统一为发布目录中的 AArch64 ELF 签名，然后生成 npm tarball。`--no-build` 复用发布目录。

构建断言放在 `build()` 或 `package()`，安装后的功能测试统一放在 `test.mjs`，不再有独立的 `check()` 阶段。同一主包或槽位的钩子在同一 Bash 进程内执行，主包和槽位之间隔离。槽位在同一 NPMBUILD 中声明，不另建独立 port。字段、钩子和执行规则的详细规范见 [NPMBUILD 配方规范](port-spec.md)。

## 上游升级与修订

```sh
npm-ports bump <port|--all> [--write] [--registry URL]
npm-ports bump-pr <port> [--base main]
npm-ports revision <port> [--set N]
```

这些命令分别用于查询上游升级、创建升级 PR 和递增移植修订号：

- `npm-ports bump` 根据 `upstream` 查询 npm registry 的 dist-tags 和版本列表。主 port 跟随指定 dist-tag，`@` port 只选择版本线内最高 semver。预览线可通过 `upstream_tag` 指定上游标签。
- `npm-ports bump --write` 精确修改 `version`、主 `source` / `sha256` 及所有引用版本字段的 `resource` 声明，重新计算下载摘要并将 revision 重置为 1。含独立版本变量、固定工具链版本或 commit 的资源保持锁定。注释、普通构建参数和补丁不做全局替换。
- 可用 `bump_<变量>` 将配方变量映射到上游 manifest 字段，例如 `bump_vips_version="config.libvips"`。bump 会从目标版本读取该字段，取满足最低版本要求的值，并同步更新引用该变量的 resource 摘要。
- 当源码 tag 只需省略 npm 预发布后缀时，可在源码目录或 resource URL 中使用 Bash 表达式 `${version%%-*}`。bump 会按基础 semver 计算对应资源的下载地址和摘要，不需要额外的版本变量。
- 当 npm 预览版本与源码 tag 或 commit 没有可靠映射时，配方必须设置 `bump=false`，防止自动升级生成错配 PR。
- `npm-ports bump-pr` 一次只处理一个 port，完成更新、按目标版本命名分支、提交并推送分支，然后创建 PR。自动化流程由已配置的 GitHub App 提供凭据。只要已有开放 PR 修改同一 port，无论是同版本还是旧版本、机器人还是人工提交，都会跳过，绝不强推或覆盖原 PR。
- `npm-ports revision` 在上游版本不变时递增移植修订号，最终版本为 `<上游版本>-<revision>`。
- revision 是发布版本号，不是触发重新编译的开关。只有需要发布新产物时才递增。纯格式调整不需要递增。需要重新发布同一上游版本的新产物时必须递增，npm 不允许覆盖已发布版本。

升级或修订后必须执行真实构建，不能只修改元数据。补丁兼容性仍需人工审查和验证。

## 发布与验证

```sh
npm-ports publish <port> [--dry-run] [--registry URL]
npm-ports validate-publish <port>
```

`npm-ports publish` 只发布通过检查的 tarball，不重新执行生命周期。日常验证使用 `--dry-run` 或临时 Verdaccio。正式发布由发布工作流完成，不要在 NPMBUILD 内执行 `npm publish`。

`npm-ports validate-publish` 打包全部产物，发布到临时 Verdaccio，校验 tarball 和 integrity，并在干净目录实际安装。推荐检查顺序见 [验证标准](verification.md)。命令总览可随时通过 `npm-ports --help` 查看。
