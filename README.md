# OpenShift docs — `enterprise-4.22` as Dogsbay MD

Generated. Do not edit by hand; the next sync overwrites everything.

| | |
|---|---|
| Upstream | [openshift/openshift-docs@`0d3597ab`](https://github.com/openshift/openshift-docs/commit/0d3597abb524d4e19875fa23cb815b47020ccf99) |
| Upstream branch | `enterprise-4.22` |
| Upstream commit date | 2026-11-20T09:17:35-05:00 |
| Distro filter | `openshift-enterprise` |
| Product version | 4.22 |
| Pages | 13658 |
| Converted by | dogsbay 0.2.0-beta.183 |

`MIGRATION.md` reports what survived conversion and what did not.

## Layout

| | |
|---|---|
| `markdown/` | the Dogsbay MD, plus `nav.yml` and `_assets/images/` |
| `site/` | generated Astro project — built by **Build Astro site** |
| `dogsbay.config.yml` | points at `./markdown`, outputs to `./site` |

Regenerate from the [`main`](../../tree/main) branch:
Actions → **1. Convert AsciiDoc → Markdown**, then
**2. Build HTML site**. Both take this branch as an input.
