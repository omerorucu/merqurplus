# MerQuR+: Changelog

## 4.2.1 (2026-12-31)

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

- **Base version:** free MerQur 3.2.1.
- **Explanation tab (new):** the Reference Book chapter of the selected analysis or template is read inside the program, offline. Parameter tables state how each option affects and should be read in the results; the concepts a reviewer would question are highlighted. Template chapters are in Turkish; in other languages an English summary of the template with its input table is shown.
- Computed results and report exports are the same as in 4.2.0.

## 4.2.0 (2026-12-31)

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

- **Base version:** free MerQur 3.2.0 (196 form-based analyses; case selection, data weights, split by groups). Result-changing fixes of 3.2.0 and earlier also apply in MerQuR+; the list is in the MerQur changelog.
- **REFI-QDA exchange (new):** projects (.qdpx) and codebooks (.qdc) are imported and exported in the Qualitative tab; information that cannot be carried is listed in a report.
- **Data selection:** templates, the Code tab and the code step in scripts apply the Data tab filter and missing-value codes; global weights and split are not applied to templates, and every card says so.
- **Qualitative module:** improvements to the framework matrix, codebook, attributes, text analysis and report.
- **Results that may change:** the code set of a theme includes sub-themes and sub-codes; discarded themes leave the outputs; code density and speaker-turn co-occurrence count participant text only; report quotes are chosen in natural order across documents; text attributes and ordinal levels are read by the rules of the Data tab.
- Template library: 251 templates in 26 categories.

## 4.0.0 (2026-12-22) — first release

> "Societies that wish to live in comfort without working, without tiring and without producing are doomed to lose first their dignity, then their freedom, and then their independence and their future."
> — Mustafa Kemal Atatürk

MerQuR+ is a free analysis environment built on the MerQur 3.0.0 base. It contains all analyses of MerQur 3.0.0 and adds 251 validated analysis templates, code execution in Python and R, and a qualitative research module.

#### Use and data
- MerQuR+ is free; anyone can install and use it without registration. Commercial use requires written permission (user agreement, Article 6). The source code is closed.
- Interpretations and reports are produced locally by rule-based methods. The program sends no data anywhere; its only network connection fetches the release information file from GitHub when you choose Help → Check for updates.

#### Base version
- MerQur 3.0.0: 184 form-based analyses, 7 map methods, APA 7 reports.

#### Templates
- **251 validated templates in 26 categories** (221 R, 30 Python), 3877 adjustable parameters. Every template has a parameter window, sample data and sample settings. Templates were compared with published sources and, where an equivalent procedure exists, with SAS. Highlights:
  - multi-criteria decision making: ranking with TOPSIS, VIKOR, MABAC, EDAS, ARAS, COPRAS, WASPAS, MOORA/MULTIMOORA, MARCOS, CoCoSo, GRA, SAW, CODAS and PROMETHEE II; entropy, CRITIC, standard deviation, MEREC and LOPCOW weights; AHP, BWM, SWARA;
  - finance: conditional extreme value VaR/ES, variance ratio tests, yield curves, technical indicators, rolling beta, liquidity measures, bankruptcy scores, Merton default model, credit scorecards, financial ratio analysis, Black–Litterman, option pricing, investment and bond valuation;
  - econometrics: ARDL/NARDL, structural-break unit roots, threshold regression and threshold VAR, cointegration and VECM, second-generation and additional panel tests, structural VAR, extended GARCH, stochastic frontier analysis, data envelopment analysis and bootstrap DEA, discrete choice, fuzzy regression;
  - clinical: clinical prediction models, penalized Cox, RMST, crossover trials, bioequivalence, parametric (binormal) and ROC-GLM ROC, reference intervals by group;
  - forest tree breeding and quantitative genetics: provenance–progeny trials, heritability and genetic correlations, selection indices, QST–FST, seed orchard diversity, clonal and multi-site trials;
  - genetics: AMOVA with sequence data, Bayesian phylogenetics with MrBayes, DNA barcoding, sequence alignment;
  - variety registration (DUS and VCU), ecology (community-weighted means, PERMANOVA and PERMDISP, occupancy models), time series (MFDFA, fractal dimension and Hurst exponent, joinpoint), text (Reinert, LDA, correspondence analysis, co-occurrence networks), NIST SP 800-22 randomness tests and more.
- **Parameter settings window:** all meaningful options of the method in the Variables, Model, Options, Advanced and Output tabs; **OK and run** runs the analysis with these settings.
- **Multilingual output:** text output, table column names and cells and code comments are shown in Turkish, English and Spanish.
- **MrBayes 3.2.9 is included** (GNU GPL v3, separate program; source code in the installation folder).

#### Qualitative research module (Qualitative tab)
- Project file (`.mqn`) with a recovery copy; TXT, DOCX, PDF, ODT, RTF, CSV and XLSX documents.
- Coding: code tree, segment coding, memos, attributes, Boolean queries, framework matrix, joint display; export to the Data tab.
- Intercoder agreement: Cohen's and Fleiss' kappa, Krippendorff's alpha, Gwet's AC1, Light's kappa, word-level agreement, unitizing alpha; a reconciliation screen.
- Text analyses: word frequency, n-grams, TF-IDF, KWIC, dictionary analysis; Turkish preprocessing.
- Correspondence analysis and co-occurrence networks (centrality measures, maximum spanning tree, Walktrap communities); figures as PNG/SVG. Results were compared with R.

#### Code tab
- Code execution with embedded Python 3.13 and your R 4.5.x installation; optionally your own Python interpreter. The active dataset is available as `df`; outputs become cards in the Results, Table, Chart and Report tabs.
- Code runs in a separate worker process: Cancel stops it within a second, and the time limit is configurable.
- **`mq` module:** MerQur's analysis engines are called from code; `mq.veriye_yaz` writes results to the Data tab after a confirmation dialog.
- **`.mqs` code steps:** each code step asks for approval in the GUI; headless runs execute code steps only with `--kod-izin`.

#### Software and citations
- Every code and template run lists MerQuR+, R/Python and the packages used, with versions and official citations. Re-running an `.mqs` script with different package versions shows a warning.
- Citation: Örücü, Ö. K. (2026). *MerQuR+: Integrated Academic Data Analysis and Reporting Platform* (Version 4.0.0; base version 3.0.0) [Computer software]. https://doi.org/10.53463/merqur.2026001

#### Installation
- Runs **side by side** with MerQur: separate folder, settings, recent files and icon.
- The installer detects an installed R and, if requested, downloads and installs R, Rtools and the R packages used by the templates.
- Installer `MerQuRPlus-4.0.0-windows-x64-Setup.exe`; installer and program are code-signed by Ömer Kamil Örücü.
- The Reference Book (10 volumes) presents each template with sample data and an independent calculation.

Contact: info@sekizgenacademy.com
