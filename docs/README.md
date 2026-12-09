<a id="docs-top"></a>

<h1 align="center">📚 cancel-parity Documentation</h1>

<p align="center">
  <em>What cancel-parity is meant to do, the order it gets built in, and what has shipped so far.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/audience-builders-8B5CF6?style=for-the-badge" alt="Audience: builders">
  <a href="ROADMAP.md"><img src="https://img.shields.io/badge/plan-ROADMAP-2ea44f?style=for-the-badge" alt="Roadmap"></a>
  <a href="../README.md"><img src="https://img.shields.io/badge/↩-repository_root-6B7280?style=for-the-badge" alt="Repository root"></a>
</p>

---

## 🗺️ Planning

| Document | What's inside |
|:---|:---|
| [**🗺️ ROADMAP.md**](ROADMAP.md) | Three build slices and the release checklist above the line, everything that waits for a public repo below it. |
| [**📋 CHANGELOG.md**](CHANGELOG.md) | Every change, newest first. Roadmap items show up here the run they're ticked. |

## 📏 How it measures

The user docs live on the docs site, not in this folder.

| Page | What's inside |
|:---|:---|
| [**🚀 Configure and run**](https://cancel-parity.ai-automation-tools.dev/docs/usage.html) | The config file, its optional keys, every command and flag, and the exit codes. |
| [**📏 What it counts**](https://cancel-parity.ai-automation-tools.dev/docs/screens.html) | What counts as a screen, a click, a typed field and a dialog, and what the runner keeps out of the report. |
| [**🔍 The six checks**](https://cancel-parity.ai-automation-tools.dev/docs/checks.html) | The six per-screen checks, what makes each fire, their default severities and how to change them. |
| [**⚖️ How the flows are compared**](https://cancel-parity.ai-automation-tools.dev/docs/parity.html) | The rule, the tolerance, payment screens, and the `toHaveCancelParity()` matcher. |

## 📦 Product and decisions

| Section | What's inside |
|:---|:---|
| [**📦 product/**](product/README.md) | The spec with its Won't list, and the build plan that marks which slices make the MVP. |
| [**⚖️ decisions/**](decisions/README.md) | Why it's TypeScript on Playwright, and why the report never gives a legal verdict. |

## 🔧 Operations

| Document | What's inside |
|:---|:---|
| [**❓ OPEN-QUESTIONS.md**](OPEN-QUESTIONS.md) | Decisions the scheduled jobs are waiting on, and the answers once they are given. |
| [**🔗 UPSTREAMS.md**](UPSTREAMS.md) | Every library, runtime and platform cancel-parity depends on, and where to check each one. |

<p align="right">(<a href="#docs-top">back to top</a>)</p>

---

<p align="center">
  <a href="../README.md">← Repository home</a> ·
  <a href="ROADMAP.md">Next: Roadmap →</a>
</p>
