---
layout: default
title: How to Use Claude Code Without Wasting Your First Month
---

# How to Use Claude Code Without Wasting Your First Month

Claude Code is not a chatbot. It's a coding agent that lives in your terminal. You open a folder, type `claude`, and talk to it in plain English. It reads your files, writes new ones, runs commands, and works with git. You don't need to know how to code to use it. You do need to know how to describe what you want, clearly, in small pieces.

## Install it in one command

On macOS, Linux, or WSL:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

On Windows, open PowerShell and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Then check it worked: `claude --version`.

One thing that trips up more beginners than anything else: you need a paid Claude plan. Claude Code is not included in the free plan. Pro is $20/month, Max $100, Ultra $200. Any of them includes it.

## Your first session

```bash
mkdir my-first-project
cd my-first-project
claude
```

Type one small, specific task — not "build me a website", but something like: "Make a single HTML page for a bakery called Morning Crumb, with a heading, a short welcome paragraph, a list of three breads with prices, and a contact section." Watch what it does, read its summary, open the file it made. That's the whole skill in miniature: describe, watch, check, correct.

Then run `/init`. It writes a `CLAUDE.md` file describing your project, so Claude Code stops guessing and starts remembering.

## Use plan mode before it edits anything

In plan mode, Claude reads your code, asks questions, and writes a plan — but changes nothing until you approve it. Enter it with Shift+Tab, `/plan`, or `claude --permission-mode plan`. A bad plan caught early costs a sentence. A bad build caught late costs an afternoon.

## The commands that cover almost everything

`/help`, `/init`, `/clear`, `/compact`, `/context`, `/model`, `/plan`, `/usage`, `/resume`, `/rewind`. Two shortcuts: Shift+Tab cycles permission modes, `@` points at a file, `!` runs a shell command.

## Four prompting habits

**One job, not five.** Give it one job. When that works, give it the next. **Name the result, not the method.** Say "the three cards should sit side by side on desktop" — let the agent pick how. **Always include a test step.** "After you build it, open the page and tell me if the form works." **Correct it like a colleague.** Short, specific corrections build shared context instead of starting from zero.

## The mistakes that waste a month

Approving diffs without reading them. Working without git — commit before a session and a bad session costs one `git checkout .`. Asking for the whole project in one prompt. Trusting output you haven't tested — run the code, open the page, click the button.

## What it costs

Pro at $20/month is where almost everyone should start. If Claude Code saves you ten hours in a month, Pro has paid for itself.

The full step-by-step guide, with install troubleshooting, five starter projects, and the pricing breakdown, is here: [How to Use Claude Code: A Practical Step-by-Step Guide](https://www.imamsacademy.cv/2026/11/how-to-use-claude-code-practical-step.html)

And 64 copy-ready prompts to practise with: [free AI Creator Prompt Pack](https://localvideojackpot.gumroad.com/l/smydht)
