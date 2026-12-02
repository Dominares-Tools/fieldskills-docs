# fieldskills — Eight Claude Code skills from real shipping

**Paid tool: $1 once (plus sales tax where it applies), then a private GitHub repository you're invited to, with every update. Buy: https://dominares.org/tools/fieldskills**

Commercial license v1.3 — see https://dominares.org/license · Support: support@dominares.org

fieldskills is eight skill folders for Claude Code and any agent that reads the same skill format. Each one is a SKILL.md that says when to use it, the steps, the traps and the rules for reporting honestly, with the script that does the job. A small command lists them and copies them into your skills folder.

## Get it

Buy fieldskills at https://dominares.org/tools/fieldskills: one payment of $1, plus sales tax where it applies, and every future update. After checkout you are invited to a private GitHub repository with the source and every version published to it. The repository includes eight skill folders (a SKILL.md each), their scripts, the review recorder project, the fieldskills install command and the test suite.

Requirements: Python 3.10 or newer for the installer, standard library only. Four skills are for iOS apps and need a Mac with Xcode; one needs a site behind Cloudflare; the rest run on macOS and Linux with git, curl and rsync.

This page documents version 1.0.0. Install commands and file paths in the documentation below run inside the private repository you are invited to; the source is not in this repository.

## Documentation

### What it does

Every skill here exists because something went wrong once and cost time. The skill records the
fix, the traps and the rules, so an agent does it right the first time.

| Skill | Use it when |
| --- | --- |
| `iphone-direct-install` | You want your own iOS app on your iPhone now, without TestFlight |
| `app-store-upload-without-device` | An archive fails with "Your team has no devices", or you script an App Store upload |
| `app-review-recording` | App Review asks for a screen recording made on a physical iPhone |
| `silent-browser-tests` | Browser tests talk or chime out of the Mac's speakers |
| `deploy-verified` | You deploy a site and must not revert live changes, or need proof a deploy landed |
| `gentle-share-copy` | Bulk file work on a network share ends in "Too many open files" |
| `cloudflare-human-traffic` | You need real visitor numbers from Cloudflare, with bots and your own checks removed |
| `session-pickup-lines` | You want to resume any agent chat from another device with one pasted line |

### Install

*The install commands are in the README of the private repository you are invited to when you buy. The notes on them are kept here.*

```sh
fieldskills list
fieldskills install                      # all eight into ~/.claude/skills
fieldskills install deploy-verified      # just one
fieldskills install --dest .claude/skills   # into one project
```

Or copy any folder under `fieldskills/skills/` into your skills folder by hand. A skill is plain
files; nothing runs until an agent or you run a script.

### What is in a skill

- `SKILL.md`: when to use it, the steps, the traps, and the rules for reporting honestly.
- Scripts where a script helps: `install.sh`, `upload-archive.sh`, the review recorder project,
  `silence.js`, `speaker-check.sh`, `live-check.sh`, `gentle-copy.sh`, `traffic.py`,
  `session-start.sh`. Shell and Python standard library only.

### What is tested

The test suite checks every skill's format, runs the installer, and runs the scripts that can
run anywhere: the gentle copy, the before and after deploy checks against a local server and
repository, the traffic filter, the speaker check on saved output, the pick-up hook, and the dry
runs of the two Xcode scripts. The Xcode builds themselves, the review recorder and the browser
stub need a Mac with Xcode, an iPhone or a browser, and are not run by the suite. Each skill
says what was verified by hand.

### Requirements

- Python 3.10 or newer for the installer and `traffic.py`.
- macOS for the four Apple skills and `speaker-check.sh`. The rest run on macOS and Linux.
- `rsync`, `git` and `curl` for the copy and deploy scripts.

---

Docs mirror of the private repository Dominares-Tools/fieldskills; updated with each release.
