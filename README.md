# Project page: Re-examining Low-Rank Adaptation for Private LLM Fine-Tuning

Static project page for the NeurIPS 2026 paper by Ali Dadsetan and Frank Rudzicz,
served at <https://alidadsetan.github.io/re-exam-lora/>.

- Paper: [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/152877) · [arXiv:2510.01137](https://arxiv.org/abs/2510.01137)
- Code: <https://github.com/alidadsetan/re-exam-private-low-rank>
- Poster: [assets/poster.pdf](assets/poster.pdf)

The page is a single `index.html` (no build step) and follows the poster's layout and its
Paul Tol "vibrant" palette. Figures in `assets/figures/` are SVG conversions of the poster
figures (`pdftocairo -svg`); `assets/poster-preview.jpg` is rendered from the poster PDF.
Everything the page loads is served from this repo, so visitors' browsers contact no third
party: the Lato and Raleway fonts are in `assets/fonts/` (SIL Open Font License) and KaTeX 0.16.11,
which renders the math, is in `assets/katex/` (MIT License).
