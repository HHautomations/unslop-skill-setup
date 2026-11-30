# Unslop: make your AI-built website look less AI-made

A free Claude skill by Damir Sokolovsky (@heydamir), licensed under CC BY 4.0: **https://github.com/heydamir/unslop**

It finds the usual "AI look" (purple gradients, glows, emoji labels, uneven spacing), picks a design direction that fits your actual product, then fixes the page in passes.

## Setup (about 2 minutes)

You need: Claude Code (a paid Claude plan).

1. In a terminal run:
   ```
   claude plugin install unslop --marketplace heydamir/unslop
   ```
   On an older Claude Code that doesn't accept `--marketplace`, run these two lines instead:
   ```
   claude plugin marketplace add heydamir/unslop
   claude plugin install unslop@heydamir
   ```
2. Save a copy of your website's folder. Then start Claude Code in the original folder (or type `/reload-plugins` if it was already open).
3. Type:
   ```
   /unslop
   ```
   and tell it which page to fix.
4. It shows you what it found and the new style it plans, then waits for your answer before it changes the page. Read both, then say yes or tell it what to change. If you tell it to just do it, it skips that wait.

## Good to know

- Before-and-after images and the redesign "story" video need Playwright (and ffmpeg for the video). The fixes themselves don't.
- Also works in Codex and Google Antigravity (see the repo).
- All credit to the author: star the repo if you use it.
