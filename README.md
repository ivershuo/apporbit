# AppOrbit

Explore historical App Store and Google Play rankings by market, chart, and date.

[Explore rankings](https://apporbit.top/) · [Example snapshot (JSON)](https://raw.githubusercontent.com/ivershuo/apporbit/a434ca1017915b86ad6d2caf84132da021b486c9/v1/snapshots/apple/US/apps/top-free/2026/09/29/20260929T145151653Z.json)

[![Freecash rose from #66 to #5 on the U.S. App Store Top Free Apps chart between September 19 and 29, 2026.](./docs/us-app-store-rank-trend.png)][september-chart]

[**AppOrbit Agent Skill**](#ai-agent-access) for ranking history, changes, and coverage.

[september-chart]: https://apporbit.top/?date=2026-09-29#ranking

## Dataset

Scheduled collection publishes versioned ranking snapshots, app metadata, and run manifests. Snapshots are organized by store, market, category, and chart, with a UTC capture time and a market-local date. The run index records chart coverage and points to individual snapshots.

[Browse the `data` branch](https://github.com/ivershuo/apporbit/tree/data/v1) · [JSON run index](https://raw.githubusercontent.com/ivershuo/apporbit/data/v1/views/agent-index-v1.json) · [Data format guide](./docs/data-format.md)

## AI agent access

Use the [AppOrbit skill](./skills/apporbit/SKILL.md) to look up historical rankings, compare rank changes, and check market coverage. The skill queries the public dataset and cites the source snapshots.

[Install the skill for OpenClaw, Claude Code, Codex, or WorkBuddy](https://apporbit.top/skill.html#install).

## Local development

Requires Node.js 22.12 or newer and pnpm 10.21.0.

```bash
pnpm install --frozen-lockfile
pnpm check
```

### Run the website locally

Use a checkout of the published `data` branch to run the read-only site with existing data.

```bash
APPORBIT_DATA_DIR=/absolute/path/to/v1 pnpm site:dev
```

Open <http://127.0.0.1:4180>. The default data directory is `.local-data/v1`. Set `PORT` to use a different port.

### Collect fresh rankings

```bash
pnpm collect:full
```

This runs the configured collection matrix and writes to `.local-data/v1`. Use `pnpm collect:full:strict` to fail the run if any target fails. Pass `--store`, `--market`, `--scope`, or `--chart` to `pnpm collect` to narrow the selection.

### Build for GitHub Pages

The [Pages workflow](./.github/workflows/pages.yml) deploys the static site from `main` using the published dataset on `data`. To build it locally, point the build at the dataset's `v1/` directory.

```bash
APPORBIT_DATA_DIR=/absolute/path/to/data-branch/v1 pnpm site:build
```

The output directory is `dist/pages`.

## Repository map

- [Collection matrix](./config/targets.json)
- [Store and market capabilities](./config/capabilities.json)
- [Store integrations](./src/adapters/)
- [JSON Schemas](./schemas/)
- [Website source](./site/)

## Licensing and data rights

AppOrbit source code, including the website and collection pipeline, is licensed under the [MIT License](./LICENSE).

Database rights owned by AppOrbit contributors, including rights in the database structure, selection, arrangement, normalization, validation, and AppOrbit-generated derived data, are licensed under the [Open Database License 1.0](./DATA-LICENSE).

The data may include third-party content such as app names, descriptions, artwork URLs, ratings, prices, and other store metadata. The ODbL does not grant rights in that content. Trademarks, artwork, store content, and other third-party material remain subject to the rights and terms of their respective owners. Reusers are responsible for determining whether their use of third-party content is permitted.

AppOrbit is not affiliated with or endorsed by Apple or Google.
