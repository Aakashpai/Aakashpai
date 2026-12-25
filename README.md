<a href="https://aakashpai.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./name-dark.svg" />
    <img src="./name-light.svg" width="720" alt="Aakash Pai. The full stop is circled and marked 24 × 24, the smallest a tap target should be." />
  </picture>
</a>

I'm a frontend developer at [HowNow](https://hownow.com) in Mumbai, working in React and TypeScript. My work code is private, so this page is what you can read: the things I build on my own, and fixes that shipped in libraries I use.

### Things I've built

- **[ui-assert](https://github.com/Aakashpai/ui-assert)** opens a page in a real browser and lists what's wrong: colours that skip the design tokens, layout that overflows, tap targets under 24 × 24, and whatever axe finds. It runs from the command line, in CI, or as an MCP server for coding agents. On [npm](https://www.npmjs.com/package/ui-assert).
- **[Kitty](https://github.com/Aakashpai/kitty)** splits trip expenses for a group and still opens with no signal. Each expense stays in the currency it was spent in, and passports go in a vault that is encrypted in the browser. [Open the sample trip](https://expense.aakashpai.com)
- **[Jot](https://jot.aakashpai.com)** turns speech into notes in Hindi, English or a mix. Whisper runs in the browser, so the audio never leaves the device.
- **[Browser tools](https://tools.aakashpai.com)** are twelve small utilities for PDFs, images, audio, QR codes and more. Nothing is uploaded.

### Shipped upstream

- **react-toastify [11.2.0](https://github.com/fkhadra/react-toastify/releases/tag/v11.2.0)**: your own CSS variables override the default theme again, without `!important`. [#1295](https://github.com/fkhadra/react-toastify/pull/1295)
- **Agentation [3.1.0](https://github.com/benjitaylor/agentation/releases/tag/v3.1.0)**: screen readers can name the toolbar's buttons ([#212](https://github.com/benjitaylor/agentation/pull/212)), typing on the page no longer triggers shortcuts while the toolbar is closed ([#210](https://github.com/benjitaylor/agentation/pull/210)), and picking an element no longer also clicks it ([#208](https://github.com/benjitaylor/agentation/pull/208)).

<sub>GitHub lists these PRs as closed because the maintainers brought them in through their own pull requests. Each thread says so.</sub>

### In review

- [date-fns](https://github.com/date-fns/date-fns/pull/4425): four months that failed to parse in Japanese Hiragana now parse
- [react-toastify](https://github.com/fkhadra/react-toastify/pull/1302): toasts stack separately in each position, newest in front

[aakashpai.com](https://aakashpai.com) · [Resume](https://aakashpai.com/resume) · [LinkedIn](https://in.linkedin.com/in/aakashpai) · [Email](mailto:aakashpai22@gmail.com)
