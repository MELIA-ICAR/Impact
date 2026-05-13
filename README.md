# The Methodology Advisor

> An open instrument for **impact assessment methodology selection** in the ICAR–SAU–KVK system.

A decision-support heuristic engine, built around a single, carefully crafted system prompt, that helps agricultural researchers diagnose their situation and select an appropriate impact assessment methodology. From variety release to KVK training to NRM intervention — from PSM to WEAI to Economic Surplus.

The repository ships as a single self-contained `index.html` file ready to deploy to GitHub Pages, plus a clean copy of the system prompt (`prompt.md`) you can paste into any frontier LLM.

---

## What's in the repo

| File | Purpose |
|------|---------|
| `index.html` | The full website — hero, problem statement, working chatbot demo, copy-able system prompt, methods library, deployment guide. One file. No build step. |
| `prompt.md` | A clean, version-controlled copy of the advisor's system prompt. Paste this as the `system` parameter when calling Claude, GPT, Gemini, or your institute LLM. |
| `README.md` | This file. |

---

## Quick start (deploy in ~20 minutes)

### 1. Create the repository

On [github.com/new](https://github.com/new), create a public repository (e.g. `methodology-advisor`). Initialize it **without** a README so you can push cleanly.

### 2. Add the three files

```bash
git init
git add index.html README.md prompt.md
git commit -m "Initial commit — methodology advisor"
git branch -M main
git remote add origin git@github.com:<user>/methodology-advisor.git
git push -u origin main
```

### 3. Switch on GitHub Pages

In the repository:

> **Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save**

Within a minute the site is live at:

```
https://<user>.github.io/methodology-advisor/
```

---

## Wiring up a real LLM

The site ships with **scripted mock responses** for offline demonstration. To enable real diagnostic conversations, route through a tiny server-side proxy. **Never expose API keys client-side** — GitHub Pages is public.

### Client side — replace `handleSend()`

In `index.html`, swap the mock-path block inside `handleSend()` for:

```js
const res = await fetch("https://your-proxy.example.org/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ messages: history })
});
const data = await res.json();
const reply = data.reply;
```

### Server side — minimal Cloudflare Worker (Anthropic)

```js
export default {
  async fetch(req, env) {
    const { messages } = await req.json();
    const r = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: {
        "x-api-key": env.ANTHROPIC_API_KEY,
        "anthropic-version": "2023-06-01",
        "content-type": "application/json"
      },
      body: JSON.stringify({
        model: "claude-opus-4-7",
        max_tokens: 1024,
        system: env.SYSTEM_PROMPT,   // paste contents of prompt.md
        messages
      })
    });
    const j = await r.json();
    return Response.json({ reply: j.content[0].text });
  }
};
```

Bind two secrets in the Worker — `ANTHROPIC_API_KEY` and `SYSTEM_PROMPT` (the contents of `prompt.md`). The same shape works for OpenAI, Google Gemini, or any institute-hosted model with a Messages-style API.

**Always set the system prompt server-side.** The client should never need to send it — that keeps the advisor's behaviour tamper-proof.

### A note on CORS

Add this to the Worker so the GitHub Pages domain can call it:

```js
return new Response(JSON.stringify({ reply }), {
  headers: {
    "Content-Type": "application/json",
    "Access-Control-Allow-Origin": "https://<user>.github.io",
    "Access-Control-Allow-Methods": "POST"
  }
});
```

---

## Customising the advisor

### Change the system prompt

Edit `prompt.md`. Then either:
- Paste the new content into your Worker's `SYSTEM_PROMPT` secret, **and**
- Update the `<pre id="promptText">` block in `index.html` so the website reflects the same prompt the LLM is using.

Keeping the two in sync matters — researchers will copy the prompt from the site and expect it to match the advisor's actual behaviour.

### Add a new method to the library

In `index.html`, find the `<section id="methods">` block. Each method is an `<article class="method">` with:
- A small SVG glyph
- A `when` tag for the use-case
- A title, description, and pill tags for tooling

Copy an existing article and adapt.

### Add starter prompts

Edit the `.quicks` block inside the chat sidebar. Each `<button class="qbtn">` has a `data-prompt` attribute that fills the input and submits.

### Change the colour palette

All colours are CSS custom properties at the top of the `<style>` block. The current palette is intentionally earthy — terracotta `--rust`, marigold `--ochre`, dryland sage `--moss`, aged paper `--paper`. Adjust to your institute's brand if needed, but keep enough contrast for accessibility (the dark `--ink` on `--paper` is WCAG AA).

---

## Custom domain

If your institute has a domain, add a `CNAME` file with one line:

```
advisor.niap.res.in
```

Point a DNS `CNAME` record from that subdomain to `<user>.github.io`, and enable **Enforce HTTPS** in the Pages settings.

---

## Design notes

- **Typography:** Fraunces (display) + Newsreader (body) + JetBrains Mono (code). All loaded from Google Fonts.
- **Aesthetic:** editorial, scholarly, agricultural. Warm earthy palette, generous whitespace, asymmetric grid. Designed to feel closer to an annual report than to a SaaS chatbot.
- **Accessibility:** semantic HTML, ARIA labels on the chat log, visible focus states, a skip link, sufficient colour contrast.
- **Print:** the system prompt section has a tailored print stylesheet so researchers can archive a paper copy of the advisor.
- **Performance:** zero JavaScript dependencies. One HTML file. Google Fonts is the only network dependency.

---

## Methods currently covered

Economic Surplus · DREAM model · Propensity Score Matching · Endogenous Switching Regression · Difference-in-Differences · Doubly Robust estimators · Fixed Effects · RCTs / cluster-RCT · Spatial econometrics · IMPACT model · Pre-post test (Wilcoxon, Mann-Whitney) · Logit/Probit · Heckman selection · Kirkpatrick 4-level · Cost-Benefit Analysis · Life-Cycle Assessment · Remote sensing + DiD · WEAI / pro-WEAI · Most Significant Change · Outcome Harvesting / Mapping · QCA · Contribution Analysis · IRR / Marginal Rate of Return · Total Factor Productivity.

---

## Credits & licence

Built as an open instrument for the ICAR–SAU–KVK research community. The system prompt and site are released for free use, adaptation, and redistribution. If you fork it for your institute, a link back is appreciated but not required.

Reference institutes mentioned: ICAR-NIAP (New Delhi), ICAR-NAARM (Hyderabad), IARI, NDRI, CIAE, IIHR, the broader SAU network, and the KVK system.

---

## Feedback

Open an issue, send a pull request, or fork freely. Methodological corrections are especially welcome — heuristics are only as good as the practitioners who refine them.
