---
title: Install source
description: Agentville installs from the main branch as one plugin.
---

# Install source

Agentville is one plugin. It installs from the `main` branch.

| Plugin | Install id | Branch |
| --- | --- | --- |
| Agentville | `agentville@minhphamdo` | `main` |

```text
/plugin marketplace add minhphamdonhat/Agentville
/plugin install agentville@minhphamdo
```

If you previously added `agentville-beta` or `agentville-dev`, uninstall that plugin and install `agentville@minhphamdo`. Those listings have been removed. Two copies clash, because they load the same names under `agentville:`.

In Chat and Cowork, remove the old plugin in **Customize**, then **Plugins**, and add **Agentville** from the **Discover** tab.

---

Last checked: 28 November 2026

Sources:

- [Agentville README](https://github.com/minhphamdonhat/Agentville#readme)
