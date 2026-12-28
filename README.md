# Teach the AI Physics · 教 AI 学物理

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**Live app:** <!-- TODO: replace with the public app URL after deployment, e.g. https://sunxin1987.github.io/teach-ai-physics/ -->
`https://<your-username>.github.io/teach-ai-physics/`

You are the teacher. **Pip**, a cheerful AI student, is confident, curious —
and sometimes confidently wrong. Teach Pip a junior-high physics topic in your
own words, quiz it, catch its classic misconception, correct it, and watch it
answer again and sum up what it learned.

你是老师，AI 学生 Pip 自信又好奇——有时还自信地答错。用自己的话给它讲一个
初中物理知识点，出题考它，抓住它的典型误解并纠正，看它重新作答并总结收获。

![Teach the AI Physics screenshot](screenshot.png)

## How to play

1. **Connect with Pollinations** (top right) and approve a small Pollen budget.
   The lesson runs on *your own* balance (BYOP — Bring Your Own Pollen);
   the developer pays nothing and never sees your key.
2. **Pick a topic** — Ohm's Law 欧姆定律， Buoyancy 浮力， Series & Parallel
   串联与并联， Pressure 压强， Density 密度， or Levers & Balance 杠杆平衡.
3. **Teach** — explain the idea in your own words, in English or Chinese.
   Pip replies in your language.
4. **Quiz the AI** — Pip answers a set question and reveals one classic
   misconception (for example, that current gets "used up" by a resistor).
5. **Correct it** — explain where Pip went wrong and why.
6. **Watch it learn** — Pip re-answers correctly and finishes with
   *"What I learned: …"*. Keep asking follow-ups, quiz again, or switch topics.

A no-login sample lesson is available by adding `?demo=1` to the app URL.

## How it works

- Single static `index.html` — vanilla HTML/CSS/JS, no build step, no backend,
  no external dependencies. Host it anywhere static (e.g. GitHub Pages).
- **BYOP flow:** the *Connect with Pollinations* button sends the user to
  `https://enter.pollinations.ai/authorize?redirect_url=<app URL>&app_key=<pk_…>`.
  After approval, Pollinations redirects back with a temporary scoped key in
  the URL fragment. The page stores it in `sessionStorage` only (this tab,
  gone when the tab closes) and calls
  `https://gen.pollinations.ai/v1/chat/completions` with it.
- **Model:** `deepseek/deepseek-v4.1-flash-1017` — inexpensive and usable with
  Quest balance, so the default experience works without paid credit.
- The publishable key (`pk_…`, the `APP_KEY` constant at the top of the
  script) only identifies the app; it cannot spend anyone's balance.
  **No secret key is shipped in this code.**
- No personal data is collected: no names, no recordings, no analytics,
  no localStorage. Chat history lives in memory for the current lesson only.

## Run it yourself

1. Create a publishable key at <https://enter.pollinations.ai>: set the
   **App URL** to where you will host this page, turn **BYOP** on, restrict
   the model to `deepseek/deepseek-v4.1-flash-1017`, and set a small budget cap.
2. Put the `pk_…` value into the `APP_KEY` constant near the top of the
   `<script>` in `index.html`.
3. Serve the folder statically, e.g. `python3 -m http.server 8000`, or push it
   to GitHub and enable GitHub Pages.
4. Open the page, connect with Pollinations, and teach Pip some physics.

## License

MIT — free to fork and remix for your own classroom.

---

Made with [Pollinations](https://pollinations.ai) 🌸
