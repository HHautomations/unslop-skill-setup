# unslop: make your AI-built website stop looking AI-built

A free Claude skill by Damir Sokolovsky (@heydamir), licence CC BY 4.0: **https://github.com/heydamir/unslop**

It finds the usual "AI look" (purple gradients, glows, emoji labels, uneven spacing), picks a design direction that fits your actual product, then fixes the page in passes.

## Setup (about 2 minutes)

You need: Claude Code (a paid Claude plan).

1. In a terminal run:
   ```
   claude plugin install unslop --marketplace heydamir/unslop
   ```
2. Start Claude Code in your website's folder (or type `/reload-plugins` if it was already open).
3. Type:
   ```
   /unslop
   ```
   and tell it which page to fix.
4. Read its audit first: it lists every AI tell it found. Then let it work through the fixes.

## Good to know

- Before-and-after images and the redesign "story" video need Playwright (and ffmpeg for the video). The fixes themselves don't.
- Also works in Codex and Google Antigravity (see the repo).
- All credit to the author: star the repo if you use it.
