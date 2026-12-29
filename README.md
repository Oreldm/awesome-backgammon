# Awesome Backgammon

A curated, community-friendly list of open-source **Backgammon**, **Tavla**, **Mahbusa (Plakoto / Tapa)**, and **Nardy** engines, AI research papers, mathematical reference tables, open datasets, free calculators, books, and online play platforms.

- **Web Edition (GitHub Pages):** [oreldm.github.io/awesome-backgammon](https://oreldm.github.io/awesome-backgammon/)

## Contents

- [Open-Source Engines & Rules Libraries](#open-source-engines--rules-libraries)
- [Open Mathematical Datasets (CC BY 4.0)](#open-mathematical-datasets-cc-by-40)
- [Interactive Calculators & Fair Dice Tools](#interactive-calculators--fair-dice-tools)
- [Foundational AI Papers & Mathematical Formulas](#foundational-ai-papers--mathematical-formulas)
- [Online Play Platforms & Federations](#online-play-platforms--federations)
- [Classic Strategy Books](#classic-strategy-books)

## Open-Source Engines & Rules Libraries

- **[GNU Backgammon (GNUbg)](https://www.gnu.org/software/gnubg/)** - Classic open-source neural-network backgammon engine, match analyzer, and rollout tool (GPL).
- **[BGBlitz](https://www.bgblitz.com/)** - Strong cross-platform backgammon AI and tutor with multiple neural nets and variant support.
- **[Mahbusa / Plakoto / Tapa Rules Engine](https://github.com/Oreldm/mahbusa-plakoto-engine)** - Zero-dependency Python & JavaScript legal-move generator, pinning engine, and mother-checker detector for Mediterranean pinning backgammon ([Docs](https://oreldm.github.io/mahbusa-plakoto-engine/)).
- **[Backgammon Elo & CSPRNG Dice Toolkit](https://github.com/Oreldm/backgammon-elo-calculator)** - Zero-dependency Python & JavaScript toolkit for K=32 Elo ratings, Keith Count, 36-roll blot hit odds, and rejection-sampling CSPRNG dice ([Docs](https://oreldm.github.io/backgammon-elo-calculator/)).

## Open Mathematical Datasets (CC BY 4.0)

- **[PipRank Open Backgammon Reference Dataset (GitHub)](https://github.com/Oreldm/backgammon-open-data)** - Clean CSV tables covering all 15 non-double opening rolls, exact 36-roll hit probabilities (distances 1-24), Kazaross-XG2 Match Equity Table (1-9 away), and Elo title ladders ([Docs](https://oreldm.github.io/backgammon-open-data/)).
- **[Zenodo Archival Release (Permanent DOI: 10.5281/zenodo.25697883)](https://zenodo.org/records/25697883)** - Peer-citable CC BY 4.0 dataset archive hosted on CERN Zenodo.
- **[Kaggle: Backgammon Reference Dataset](https://www.kaggle.com/datasets/oreldm/piprank-open-backgammon-reference-dataset)** - Public Kaggle mirror of the 15 opening rolls, 36-roll shot odds, and Kazaross-XG2 MET.
- **[Kaggle: Mahbusa, Plakoto, Tapa & Global Variants Dataset](https://www.kaggle.com/datasets/oreldm/mahbusa-plakoto-tapa-and-backgammon-variants-rules)** - Structured comparison of 10 Backgammon and Tables variants ([Hugging Face mirror](https://huggingface.co/datasets/oreldm/mahbusa-plakoto-tapa-rules-dataset)).
- **[Backgammon Quick Reference Gists](https://gist.github.com/Oreldm/5069bc714047172a8c57842439f40f87)** - Opening rolls & 1-12 hit odds, plus [Doubling Cube, Keith Count & Crawford Rule Cheat Sheet](https://gist.github.com/Oreldm/707b3cd70151a317e315de74f465fc77).

## Interactive Calculators & Fair Dice Tools

- **[Fair CSPRNG Backgammon Dice Roller](https://piprank.com/backgammon-dice-roller)** - Browser dice roller powered by `crypto.getRandomValues` rejection sampling (zero modulo bias) with doubles tracking and live 2-12 chart ([Hugging Face Space](https://huggingface.co/spaces/oreldm/backgammon-math-toolkit)).
- **[Pip Count & Keith Count Race Calculator](https://piprank.com/pip-calculator)** - Interactive point-by-point pip counter computing Keith Count, Kleinman Rule, and Thorp Count with Double/Take/Pass verdicts.
- **[36-Roll Dice & Hit Probability Calculator](https://piprank.com/dice-calculator)** - Live 6x6 matrix for multi-blot shots (1-24), bar re-entry vs dance probabilities, and doubles odds.
- **[Doubling Cube Equity Calculator](https://piprank.com/cube-calculator)** - Money-game and match-score equity solver (including Crawford game adjustments) + [Kazaross-XG2 Match Equity Table](https://piprank.com/match-equity-table).
- **[Backgammon Elo Rating Calculator](https://piprank.com/elo-calculator)** - K=32 win expectancy and Elo delta calculator.

## Foundational AI Papers & Mathematical Formulas

- **Gerald Tesauro (1995) - TD-Gammon:** Temporal-difference self-play neural network that reached world-class backgammon strength and revolutionized reinforcement learning.
- **Tom Keith - Keith Count:** High-accuracy pure-race doubling formula adjusting raw pip counts for home-board wastage (`+2` extra on 1-pt, `+1` extra on 2-pt, `+1` empty high points) plus `1/7` leader tax.
- **Danny Kleinman - Kleinman Rule:** Analytical race equity approximation `u = (D + 4) / (2 * sqrt(S - 4))`.
- **Engineering Write-Up:** [Eliminating Modulo Bias in Online Backgammon Dice (CSPRNG Rejection Sampling)](https://oreldm.medium.com/how-to-eliminate-modulo-bias-in-online-backgammon-dice-csprng-rejection-sampling-7e1fa568d88b) ([DEV.to edition](https://dev.to/oreldamari/eliminating-modulo-bias-in-backgammon-dice-csprng-rejection-sampling-live-spectating-in-webgl-oj3)).

## Online Play Platforms & Federations

- **[PipRank](https://piprank.com/)** - Free online Classic Backgammon & [Mahbusa (Plakoto / Tapa)](https://piprank.com/mahbusa) with separate Ranked Elo ladders, 30-minute Arenas, [Watch Live spectating](https://piprank.com/watch-live-backgammon), 25-stage offline Story Mode, 37 Academy lessons, and [zero forced ads](https://piprank.com/backgammon-no-ads) across Web, iOS, and Android.
- **[USBGF (U.S. Backgammon Federation)](https://usbgf.org/)** - Official US tournament organization, rules, and ratings.
- **[Backgammon Galore (bkgm.com)](https://bkgm.com/)** - Historic archive of backgammon articles, variants, and reference guides.
- **[Best Free Online Backgammon Sites Compared (2026)](https://piprank.com/compare/best-backgammon-sites)** - Factual side-by-side comparison across ads, Elo, mobile apps, and Mahbusa support.

## Classic Strategy Books

- **Paul Magriel** - *Backgammon* (1976): The timeless foundation covering opening theory, priming, backgames, and cube handling.
- **Bill Robertie** - *Backgammon for Winners* & *501 Essential Backgammon Problems*: Practical tactical drills and cube discipline.
- **Kit Woolsey** - *How to Play Tournament Backgammon*: Match play, Crawford / post-Crawford dynamics, and doubling cube equity.
- **Michihito Kageyama (Michy)** - *Opening Concepts* & *Endgame Technique*: Modern computer-verified tournament theory.

## Contributing

Pull requests adding open-source engines, peer-reviewed papers, variant rules, or free educational tools are welcome!
