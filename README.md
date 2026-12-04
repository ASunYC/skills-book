# Skills Book

<div align="center">

<img alt="Version" src="https://img.shields.io/badge/version-0.2.0-blue.svg"> <img alt="Node.js" src="https://img.shields.io/badge/node.js-22+-green.svg"> <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-blue.svg">

**Language / 语言**

[English](./README.en-US.md) | [中文](./README.zh-CN.md)

</div>

---

## English

Skills Book is an agent skill marketplace for aggregating high-quality skills from multiple sources. It organizes skills by category, supports browsing, search, GitHub stars ranking, and lets an Agent install or uninstall skills automatically.

- Browse skill categories
- Search skills by name, description, or category
- View TOP rankings by GitHub stars
- View hot rankings by stars and repository freshness
- Install and uninstall skills with Agent commands
- Build a local SQLite Skills Wiki for semantic lookup and graph export
- Export static discovery data for the Skills Book, Skills Hot, and Skills Shop pages

Read the full English documentation: [README.en-US.md](./README.en-US.md)

## 中文

Skills Book 是一个面向 Agent 的技能宝典，用来聚合多个平台的高质量技能，按分类整理，支持浏览、搜索、TOP 排行，并可让 Agent 自动安装或卸载技能。

- 浏览技能分类
- 按名称、描述或分类搜索技能
- 按 GitHub Stars 查看热门排行
- 通过 Agent 命令安装和卸载技能
- 构建本地 SQLite Skills Wiki，支持语义查询和图谱导出
- 为 Skills Book、Skills Hot 和 Skills Shop 页面导出静态数据

查看完整中文文档：[README.zh-CN.md](./README.zh-CN.md)

---

## Quick Start

Run the CLI directly from a checkout with Node.js 22 or newer. Browsing and search use a local index, so fetch it first:

```bash
git clone https://github.com/ASunYC/skills-book.git
cd skills-book
node scripts/skills-book.mjs fetch --force
node scripts/skills-book.mjs categories
node scripts/skills-book.mjs search "testing"
node scripts/skills-book.mjs hot 20
```

After installing this repository as an agent skill, the `/skills-book` wrapper provides the same commands in Claude Code, Codex, and OpenCode:

```bash
/skills-book fetch --force
/skills-book categories
/skills-book search "testing"
/skills-book top 20
/skills-book hot 50
/skills-book install "stripe/reasoning"
```

The command definitions are in [`.claude/commands/skills-book.md`](./.claude/commands/skills-book.md), [`.codex/commands/skills-book.md`](./.codex/commands/skills-book.md), and [`.opencode/commands/skills-book.md`](./.opencode/commands/skills-book.md). Use the matching file when installing the slash command into a specific agent. The repository also includes the generic [command reference](./commands/skills-book.md).

From a checkout, `node scripts/skills.mjs <command>` uses the same command wrapper without installing an agent integration. It accepts aliases such as `find` for `search`, `refresh` for `fetch`, and `query` for `wiki-query`; the underlying CLI remains `scripts/skills-book.mjs`.

The core discovery CLI needs no `npm install`. The optional SQLite wiki workflow uses `llm-wiki-build-skill`; see the language-specific guides for setup and commands.

`fetch --force` downloads a fresh index; browsing commands then read the cache under `~/.claude/skills-book/cache/`. Set `GITHUB_TOKEN` when fetching large indexes to increase GitHub API limits. See the language-specific guides for cache behavior and configuration.

If a search result looks stale, refresh the index and then query it again:

```bash
node scripts/skills-book.mjs fetch --force
node scripts/skills-book.mjs search "testing"
node scripts/skills-book.mjs info "stripe/reasoning"
```

Skills added with `add` are kept in `manual-skills.json` and survive a fetch. The cache is local to the machine running the CLI; refreshing it does not change the published website until the export is run in the site repository.

## Website data

The skill index is maintained here. The static website is maintained in [ASunYC.github.io](https://github.com/ASunYC/ASunYC.github.io). To regenerate its Skills Shop export from a local checkout:

```bash
node scripts/skills-book.mjs shop-export ../ASunYC.github.io/docs/public/data
```

This writes generated data for the site; review the resulting diff in the website repository before publishing it.

The [site refresh workflow](https://github.com/ASunYC/ASunYC.github.io/blob/master/.github/workflows/refresh-skills-data.yml) runs the fetch, wiki build, export, and hot-list generation steps automatically. `shop-export` changes local site files; it does not publish the website by itself.

## Links

- Homepage: https://asunyc.github.io/
- Skills Book: https://asunyc.github.io/skills-book/
- Skills Hot: https://asunyc.github.io/skills-hot/
- Skills Shop: https://asunyc.github.io/skills-shop/
- Issues: https://github.com/ASunYC/skills-book/issues
