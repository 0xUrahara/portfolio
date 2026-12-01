---
title: "DOM XSS in My Own Terminal — Found, Fixed, Disclosed"
date: 2026-11-30
draft: false
case_id: "RPT-001"
category: "dom-xss"
case_status: "self-disclosure"
methodology:
  - "architecture mapping"
  - "DOM sink tracing"
  - "controlled validation"
description: "How a DOM-based XSS in this site's own interactive terminal was found, why the original guard was part of the problem, and how the sink was removed entirely (fixed in commit becfcf3)."
tags: ["xss", "dom", "javascript", "case-study"]
github: "https://github.com/0xUrahara/portfolio/commit/becfcf39c505a17d9df90103234c27777930445e"
---

> **Target:** 0xurahara.com (this website — my own, so full disclosure)
> **Vulnerability class:** DOM-based Cross-Site Scripting (DOM XSS)
> **Status:** Fixed in commit `becfcf3`, disclosed by the site owner

This site opens with an interactive fake terminal — the hero section. While auditing my own site, I found that the terminal's output path could execute arbitrary HTML injected through command input. This writeup covers what the bug was, why the "protection" around it was part of the problem, and how the fix removed the sink entirely.

## Context

The terminal hero renders an output log and echoes every command back to the screen. Historically, the echo path looked like this:

```javascript
// Echo the command
printLine(`<span class="terminal-prompt">guest@0xurahara:~$</span> ${cmd}`);
```

And `printLine()` decided *at print time* how to render its argument:

```javascript
function printLine(text) {
    const line = document.createElement('div');
    line.className = 'terminal-line';

    // If text contains HTML tags, use innerHTML (for our controlled output)
    // Otherwise use textContent (for user input)
    if (text.includes('<') && text.includes('>')) {
        line.innerHTML = text;
    } else {
        line.textContent = text;
    }

    terminalOutput.appendChild(line);
}
```

## Root cause

The design made a trust decision on **string shape rather than on data origin**. The function sniffed its input — "does this look like it contains tags?" — and if the heuristic matched, it handed the string to `innerHTML`, which parses HTML in the page's origin.

That breaks two fundamentals of client-side security:

1. **The sink is the problem, not the input.** Whether a string "looks dangerous" is unanswerable at render time; whether it is *attacker-controlled* is knowable at the data-flow level. This call site threw that knowledge away and re-derived a guess from syntax.
2. **The heuristic was trivially invertible.** Because the attacker's payload *must* contain `<` and `>` to execute, `text.includes('<') && text.includes('>')` is true for exactly the strings that should never reach `innerHTML`. The check selected malicious input for the dangerous path.

One caveat kept this below a textbook DOM XSS: the command echo was fed from the terminal's own input box, so the realistic path today was **self-XSS** — a visitor attacking their own session. But the sink pattern is the finding. Nothing in the code prevented a future feature (deep links, shared command snippets, remote output, analytics payloads) from feeding attacker-controlled data into the same call chain and escalating self-XSS into real reflected or stored XSS.

## Attack path (demonstrated)

Typing a payload as a "command":

```
<img src=x onerror=alert(document.domain)>
```

The echo path concatenated it into the template string, the heuristic matched, `innerHTML` parsed it, and JavaScript executed in the site's origin. A real payload would not alert — it would keylog further terminal input, alter the page, or reach for anything else in-origin, including the PGP/contact section a visitor is taught to trust. On a site whose entire premise is security credibility, having `alert(document.domain)` owned by the fake terminal is precisely the wrong kind of easter egg.

## The fix (commit `becfcf3`)

The fix removed the sink instead of sanitizing around it:

```javascript
function printLine(text) {
    const line = document.createElement('div');
    line.className = 'terminal-line';
    line.textContent = text;                 // always a text node
    terminalOutput.appendChild(line);
}

// Echo "guest@0xurahara:~$ <cmd>" built entirely from DOM nodes —
// user input is rendered as a text node and can never execute as HTML
function printPromptLine(cmd) {
    const line = document.createElement('div');
    line.className = 'terminal-line';

    const prompt = document.createElement('span');
    prompt.className = 'terminal-prompt';
    prompt.textContent = 'guest@0xurahara:~$';

    line.appendChild(prompt);
    line.appendChild(document.createTextNode(' ' + cmd));
    terminalOutput.appendChild(line);
}
```

The prompt styling that motivated the `innerHTML` escape hatch in the first place is rebuilt node-by-node, so styled output and attacker data never share a parsing context. `clearTerminal()` also switched from `terminalOutput.innerHTML = ''` to `terminalOutput.replaceChildren()` for consistency. No output path in the file parses HTML anymore — there is no sink to feed.

## Lessons

- **Encode at the boundary, trust nothing by convention.** "Our own strings are safe" is how every `innerHTML` sink gets born. If a string ever contains data, build DOM nodes instead of parsing markup.
- **If your sanitizer is a shape check, you've written an attacker's router.** Any rule of the form "if it looks like X, do the dangerous thing" selects payloads for the dangerous path.
- **Audit your own sites first.** The bug lived on the landing page of a security portfolio. Self-auditing your public surface is both the cheapest hunting you'll ever do and, in this case, the cheapest first writeup.

## Disclosure

Found by the site owner on their own site, fixed the same evening, and the fix commit is public: [`becfcf3`](https://github.com/0xUrahara/portfolio/commit/becfcf39c505a17d9df90103234c27777930445e).
