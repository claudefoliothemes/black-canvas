# Black Canvas

A still theme for the Claude Code desktop app in the colors of the T3 Code app's dark mode: a true black page, charcoal cards, and a blue accent.

![A chat window on a true black page with charcoal cards, near-white text, and blue, green, and amber code colors](assets/screenshot.png)

> **Unofficial fan theme.** This theme is not made by, endorsed by, affiliated with, or maintained by T3 Tools, Inc. "T3 Code" is their trademark, named here only to say where the colors come from. No logo, wordmark, icon, or artwork from the app is in it.

## What it does

- **The page** is true black, so dark pixels stay off on an OLED screen.
- **Cards, code blocks, and the message box** are charcoal (`#111111`), and raised parts are a step lighter (`#1e1e1e`).
- **Text** is near-white (`#f5f5f5`), with gray (`#a1a1a1`) for the quieter lines.
- **The accent** is blue (`#346bf1`). Green, amber, and red mark success, warnings, and errors.
- **The terminal** gets the same colors: after installing, run `/theme` in a Claude Code terminal session and pick Black Canvas.
- **Nothing moves**, so it costs nothing to run.

Use dark mode.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install black-canvas --marketplace claudefoliothemes/black-canvas
```

From a shell:

```
claude plugin install black-canvas --marketplace claudefoliothemes/black-canvas
```

In the desktop app, click **+** next to the prompt box, then **Plugins**, **Add marketplace** with `claudefoliothemes/black-canvas`, then **Add plugin**. Restart the app if the theme does not show straight away.

To remove it:

```
claude plugin uninstall black-canvas
```

## Where the colors come from

The color values were read from the dark mode part of `apps/web/src/index.css` in the open-source [pingdotgg/t3code](https://github.com/pingdotgg/t3code) repository, which is MIT licensed (Copyright (c) 2026 T3 Tools Inc.). Nothing else from that repository is used.

## What is in it

| File | What it does |
| --- | --- |
| `hooks/register.tsx` | Sets the colors and the plain black backdrop |
| `hooks/make-colors.js` | Builds the full color set from a few base colors |
| `themes/black-canvas.json` | The same colors for the terminal's `/theme` picker |

The theme runs no commands and makes no network calls.

## More themes

This one stands on its own. The ClaudeFolio collection of original themes, with OLED Black and a dozen editor color schemes, is at [claudefolio.com/themes](https://claudefolio.com/themes).

## License

The code is MIT licensed. The license covers the code; it grants nothing in the T3 Code name or brand, which belong to T3 Tools, Inc.
