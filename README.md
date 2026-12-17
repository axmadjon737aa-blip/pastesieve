# PasteSieve

A small Windows tray app that hides API keys and labelled passwords when you copy text, before you paste them into an AI chat.

```
You copy   OPENAI_API_KEY=sk-proj-...
You paste  OPENAI_API_KEY=[HIDDEN:OpenAI]
```

Need the real value in your own file? Press **Ctrl+Alt+Z**. It is hidden again after 30 seconds.

It also cleans text copied from a terminal: extra margins, trailing spaces and broken links.

## Get it

- [7-day free trial](https://pastesieve.gumroad.com/l/pastesieve-trial): every feature, no card needed.
- [Full version, $5](https://pastesieve.gumroad.com/l/pastesieve): updates to version 1 included, 30-day refund. $5 is the launch price.

This repository only holds the description. The source code is not public.

## What it does not do

- It misses passwords copied on their own, key formats it does not know, and text inside images.
- If Windows clipboard history (Win+V) is on, it also removes the hidden original from it. If clipboard sync across devices is on, the original may already have been sent. Other clipboard managers may keep their own copy.
- It is a safety net for common mistakes, not a guarantee. If you think a key leaked, replace it.

## Before you try it

- Tested on Windows 10 22H2. Not yet tested on Windows 11, Windows Terminal or VS Code.
- The program is unsigned, so Windows may show a warning.
- No admin rights needed. It has no network code and never saves your clipboard to disk.

## Feedback

Which key formats should it catch? Open an issue and tell me. Do not paste real keys.

## Alternatives

Free tools cover parts of this. CleanPaste tidies terminal text. ClipGuard hides secrets and is free for noncommercial use.
