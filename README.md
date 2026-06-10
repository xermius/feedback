# Xermius — Feedback & Bug Reports

Feedback intake for **[Xermius](https://xermius.com)**, the SSH Terminal Manager available across **Desktop**, **Mobile**, and the **Web**.

This repository is where you tell us what's broken, what's missing, and what could be better. Every report is read and triaged by the team.

> **This repo is _not_ the Xermius source code.** It exists only to collect feedback. Please don't open pull requests here — open an issue instead.

---

## How to report

Pick the template that matches what you want to say:

| I want to… | Open this |
|---|---|
| 🐞 Report something broken or crashing | **[Bug report →](https://github.com/Xermius/feedback/issues/new?template=bug_report.yml)** |
| 💡 Request a feature or improvement | **[Feature request →](https://github.com/Xermius/feedback/issues/new?template=feature_request.yml)** |
| 💬 Share general feedback or an idea | **[Feedback →](https://github.com/Xermius/feedback/issues/new?template=feedback.yml)** |

Each template is a short form — fill in the fields and submit. The more detail you give (steps, version, screenshots), the faster we can act.

### Before you post

- **Search [existing issues](https://github.com/Xermius/feedback/issues?q=is%3Aissue)** first — someone may have already reported it. A 👍 on an existing issue helps us prioritize more than a duplicate.
- Include your **app version** and **platform** — without them we often can't reproduce the problem.

---

## Supported platforms

| Platform | App | How to find your version |
|---|---|---|
| 🖥️ **Desktop** | Xermius for Windows / macOS / Linux | Menu → **About Xermius**, or **Settings → About** |
| 📱 **Mobile** | Xermius for iOS / Android | **Settings → About** |
| 🌐 **Web** | [xermius.com](https://xermius.com) | Footer / account menu |
| ⌨️ **CLI / Backend** | SSH backend & terminal tooling | Version shown on startup / `--version` |

---

## What happens after you submit

1. **Triage** — we label your issue by platform (`platform: desktop`, `platform: mobile`, …) and type (`type: bug`, `type: feature`, `type: feedback`).
2. **Follow-up** — we may ask for more detail (logs, repro steps). Watch for a reply.
3. **Resolution** — bugs are fixed in an upcoming release; we close the issue with a note on which version ships the fix.

---

## ⚠️ Privacy & security

Reports here are **public**. Before you post, scrub anything sensitive from logs, screenshots, and text:

- **Never** paste passwords, private SSH keys, API tokens, or `.pem` / `id_rsa` contents.
- Redact server hostnames, IP addresses, and usernames you don't want public.
- If your report contains sensitive details, email us instead (below) rather than opening a public issue.

---

## Other ways to reach us

- 🌐 Website — **[xermius.com](https://xermius.com)**
- ✉️ Email — **support@xermius.com** (use this for security reports or anything private)

Thanks for helping make Xermius better. 🙌
