<div align="center">

<img src="icon/MerQuRPlus_icon_256.png" alt="MerQuR+" width="160" />

# MerQuR+

### *Analysis beyond the form: validated templates, code and the MerQur engine in one place*

**ANALYZE · MODEL · INTERPRET · REPORT**

*İNCELE · MODELLE · YORUMLA · RAPORLA*

**Integrated Academic Data Analysis & Reporting Platform**
*by Ömer K. Örücü*

---

![Version](https://img.shields.io/badge/version-4.2.0-5B21B6?style=flat-square)
![Base](https://img.shields.io/badge/base%20MerQur-3.2.0-7C3AED?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-blue?style=flat-square)
![Languages](https://img.shields.io/badge/i18n-TR%20%7C%20EN%20%7C%20ES-success?style=flat-square)
![Templates](https://img.shields.io/badge/validated%20templates-251%20in%2026%20categories-5B21B6?style=flat-square)
![Free](https://img.shields.io/badge/free%20to%20use-commercial%20use%20by%20permission-green?style=flat-square)

**[⬇ Download MerQuR+ 4.2.0 for Windows](https://github.com/omerorucu/merqurplus/releases/latest)**

</div>

---

## 🔍 What is MerQuR+?

**MerQuR+** is built on [MerQur](https://github.com/omerorucu/merqur) and is free to use. It contains
**everything in MerQur 3.2.0** (196 form-based analyses, 7 map methods, APA 7 reports) and adds
**251 validated analysis templates**, a **Code tab** and a **Qualitative tab** for analyses that a form cannot express:
advanced econometrics, clinical prediction, phylogenetics, forest tree breeding, custom models, simulations and more.

Every template opens with a **parameter window** that exposes all meaningful options of the underlying
method. Its results become cards in MerQur's **Results, Table, Chart and Report** tabs, go into the DOCX
report with a **"Software and citations"** section, and are saved with the project.

<div align="center">

| **251** | **26** | **3877** | **APA 7** |
|:---:|:---:|:---:|:---:|
| Validated<br>templates | Template<br>categories | Adjustable<br>parameters | Reports with software<br>citations |

</div>

MerQuR+ installs **side by side** with MerQur: separate folder, settings, recent files and
Start-menu icon. Installing or removing one does not affect the other.

---

## ✨ What MerQuR+ adds

### 📚 Template library: 251 validated analyses
- Each template was **validated against a published source** (package vignette, textbook table or article)
  and, where an equivalent procedure exists, **against SAS** (typical differences 1e-6 to 1e-12). Where R
  and SAS define a quantity differently, the template states which definition it uses.
- **Parameter settings window** (or double-click a template): variables and options are arranged in
  tabs (**Variables, Model, Options, Advanced, Output**) covering all meaningful options of the method;
  **OK and run** runs the analysis with these settings.
- Sample data and sample settings for every template; output fully translated (TR / EN / ES: text,
  tables, comments, SAS equivalents).

| Category | # | Examples |
|---|:---:|---|
| Genetics & genomics | 32 | provenance–progeny trials, heritability and genetic correlations, selection indices, QST–FST, seed orchard diversity, clonal and multi-site trials, AMOVA (genotypes and DNA sequences, ΦST), Bayesian phylogenetics with MrBayes, DNA barcoding and species delimitation, sequence alignment, haplotype networks, neutrality tests, GWAS, QTL mapping |
| Causal inference & panel econometrics | 19 | double machine learning, AIPW, TMLE, synthetic control, staggered DiD, regression discontinuity, second-generation panel tests (CD, CIPS, Pedroni, Kao, Dumitrescu–Hurlin, CCE/AMG), additional panel tests (Mundlak/Chamberlain, panel IV, Driscoll–Kraay, double-clustered and PCSE/FGLS standard errors, Hausman, Fisher–Johansen) |
| Regression & efficiency models | 19 | stochastic frontier analysis, data envelopment analysis, bootstrap DEA and Malmquist index, discrete choice (mixed, nested, latent-class logit, WTP), distribution fitting, robust ANOVA, beta regression, hurdle, fuzzy linear and nonlinear regression |
| Time series | 24 | multifractal DFA (MFDFA), fractal dimension and Hurst exponent estimators, structural VAR, extended GARCH, ARDL / NARDL bounds test, structural-break unit roots, Toda–Yamamoto, joinpoint and interrupted time series, ARFIMA, DCC-GARCH, threshold regression and threshold VAR, unit root family (Phillips–Perron, KPSS, Fourier ADF/KPSS), cointegration with breaks and VECM, Fourier Toda–Yamamoto causality |
| Mixed models | 15 | factor analytic models for multi-environment trials, bioequivalence and non-compartmental PK analysis, ordinal mixed models, glmmTMB families, nlme |
| Survival | 14 | clinical prediction models (TRIPOD: splines, bootstrap validation, calibration, decision curves, nomogram), penalized Cox, RMST regression, multi-state models |
| Finance | 14 | conditional extreme value VaR and expected shortfall (GARCH, GARCH-POT; Kupiec, Christoffersen, Basel, McNeil–Frey and Acerbi–Szekely tests), variance ratio tests, yield curves, technical indicators, rolling beta, liquidity measures, bankruptcy scores, Merton default model, credit scorecards, financial ratio analysis, Black–Litterman portfolios, option pricing, investment valuation, bond valuation |
| Multi-criteria decision making | 5 | ranking methods (TOPSIS, VIKOR, MABAC, EDAS, ARAS, COPRAS, WASPAS, MOORA/MULTIMOORA, MARCOS, CoCoSo, GRA, SAW, CODAS, PROMETHEE II), objective weights (entropy, CRITIC, standard deviation, MEREC, LOPCOW), AHP, BWM, SWARA |
| Multivariate | 11 | Westfall–Young resampling tests, Bayesian networks, compositional and functional data |
| Psychometrics | 10 | network psychometrics, cognitive diagnosis, many-facet Rasch, DIF |
| Structural equation models | 9 | RI-CLPM and latent change scores, Bayesian SEM, ESEM, growth mixture |
| Design of experiments | 13 | variety registration (DUS and VCU), crossover trials, mixture experiments, diallel and line × tester, augmented blocks, Latin squares |
| Meta-analysis | 8 | proportion meta-analysis (GLMM), network, multivariate and multilevel meta-analysis |
| Spatial | 8 | spatio-temporal kriging, cokriging, MGWR, areal Bayesian CAR, point processes |
| Ecology | 6 | community-weighted means along environmental gradients (trait CWM, row/column/max permutation tests, Tukey letter groups), occupancy and N-mixture models, capture–recapture, diversity, PERMANOVA and dispersion (PERMDISP) |
| Quality, resampling, survey, smoothing, Bayesian, simulation, missing data, extreme values, method comparison, text | 42 | Reinert classification, LDA topic model, text correspondence analysis and co-occurrence networks, word frequency and KWIC, dictionary analysis, parametric (binormal) and ROC-GLM ROC, reference intervals by group, cluster sampling, multivariate control charts, non-normal process capability, structural topic model, control charts, block bootstrap, raking, GAMLSS, brms, power by simulation, multilevel imputation, GEV/GPD, Deming |
| Starters | 2 | empty Python and R templates |

**MrBayes 3.2.9 is included**: Bayesian phylogenetic analyses run with the bundled MrBayes; nothing else to install.

### 🗂️ Qualitative tab: coding, agreement and text analysis
- **Projects** of interviews and documents (TXT, DOCX, PDF, ODT, RTF, CSV, XLSX) in a `.mqn` file with a recovery copy.
- **Coding**: code tree, segment coding, memos, document attributes, Boolean queries, framework matrix and joint display; coded data can be sent to the Data tab.
- **Intercoder agreement**: Cohen's and Fleiss' kappa, Krippendorff's alpha, Gwet's AC1, Light's kappa, word-level agreement and unitizing alpha, with a reconciliation screen.
- **Text analyses**: word frequency, n-grams, TF-IDF, KWIC and dictionary analysis with Turkish preprocessing; search hits can be coded.
- **Correspondence analysis and co-occurrence networks** of words and codes (centrality measures, maximum spanning tree, Walktrap communities), with PNG/SVG figures.
- **REFI-QDA exchange:** open and export projects (`.qdpx`) and codebooks (`.qdc`) to move work to and from other qualitative analysis programs; what the standard cannot carry is listed in a report.
- Results are checked against R; six qualitative R templates (Reinert, LDA, correspondence analysis, co-occurrence network, word frequency and KWIC, dictionary analysis) extend the analysis.

### 🧾 Software and citations, for your methods section
Every run lists the software used, ready to paste into a paper: MerQuR+, the R or Python version, and
every package used **with its version and its official citation** (and MrBayes when it was run). The
section stays in the report even when the code appendix is turned off. The package versions are also
stored with `.mqs` scripts; re-running a script with different package versions shows a warning.

### 🧑‍💻 Code tab: Python and R
- **Embedded Python 3.13** with numpy, scipy, pandas, statsmodels, scikit-learn and matplotlib. Nothing to install.
- **R** (4.5.x) through your own R installation, detected automatically. Missing packages come with a ready `install.packages(...)` suggestion.
- **Your own Python**, if you need packages beyond the embedded set.
- The active dataset is available as **`df`** in both languages. Safe execution in a separate process, **Cancel stops it within a second**, configurable time limit, error-line highlighting, run history.

### ⚙️ MerQur engine from code
The `mq` module calls MerQur's own analysis engines from Python, for example `mq.ttest(df, "y", "g")` or
`mq.mediation(...)`, and returns exactly the text MerQur's form would produce. `mq.veriye_yaz(...)` writes
new columns or filtered rows back to the Data tab **after a confirmation dialog**, and the change can be undone.

### 🔒 Your data stays on your computer
Interpretations and reports are produced locally by rule-based methods. MerQuR+ has no AI service and sends
**no data** anywhere.

### 📜 Scripts (.mqs) with code steps
In the GUI each code step asks for approval; headless runs execute code steps only with `--kod-izin`.

---

## 💻 System requirements

| | |
|---|---|
| **Operating system** | Windows 10 or 11, 64-bit |
| **Disk** | about 1.5 GB |
| **Memory** | 8 GB recommended |
| **R (recommended)** | R 4.3 or newer, needed for the R templates (221 of 251). The installer can detect R, download the latest R and **Rtools** (needed to compile brms and blavaan models) and install the R packages the templates use. This takes some time and needs an internet connection; you can skip it and install them later. |
| **Internet** | needed only during installation (R, Rtools and R packages). Afterwards MerQuR+ connects only when you start **Help → Check for updates** yourself, and no data is sent. |

macOS and Linux builds of MerQuR+ are not available yet. MerQur runs on all three.

---

## 📥 Installation and updates

1. Download **`MerQuRPlus-4.2.0-windows-x64-Setup.exe`** from the [latest release](https://github.com/omerorucu/merqurplus/releases/latest).
2. Run the installer. The publisher is shown as **Ömer Kamil Örücü** (code-signed).
3. On first start, read and accept the **MerQuR+ user agreement**.

To update, install the new version over the existing one; your settings and templates are kept.
**Help → Check for updates** tells you when a new version is available.

---

## 📄 Terms of use

MerQuR+ is **free**:

- Anyone can install and use it; the program opens without registration. [MerQur](https://github.com/omerorucu/merqur) is a separate program.
- **Commercial use requires written permission** (user agreement, Article 6). The source code is closed: free of charge does not mean open source.
- Distribution is through **Sekizgen Academy**, the authorized distributor.

📧 **For permission for commercial use:** [info@sekizgenacademy.com](mailto:info@sekizgenacademy.com) · 🌐 [sekizgenacademy.com](https://sekizgenacademy.com)

User agreement: [EULA-MerQuRPlus-EN.md](EULA-MerQuRPlus-EN.md) · [EULA-MerQuRPlus-TR.md](EULA-MerQuRPlus-TR.md)

**Third-party software:** MerQuR+ includes MrBayes 3.2.9 (GNU GPL v3) as a separate program; its
unmodified source code is in the installation folder. R packages are not
distributed with MerQuR+.

The MerQuR+ source code is not public. This repository is for distribution only (installer, user
agreement, release notes).

---

## 📖 Citation

> Örücü, Ö. K. (2026). *MerQuR+: Integrated Academic Data Analysis and Reporting Platform* (Version 4.2.0; base version 3.2.0) [Computer software]. https://doi.org/10.53463/merqur.2026001

Please also cite the R packages and programs listed in the "Software and citations" section of your results.

Registered work: T.C. Ministry of Culture and Tourism, registration no. **2026/18517**.

---

<details>
<summary><b>🇹🇷 Türkçe</b></summary>

## MerQuR+ nedir?

**MerQuR+**, [MerQur](https://github.com/omerorucu/merqur) üzerine kuruludur ve ücretsizdir. **MerQur 3.2.0'ın
tamamını** (196 form tabanlı analiz, 7 harita yöntemi, APA 7 raporları) içerir; buna **251 doğrulanmış
analiz şablonu**, formla ifade edilemeyen analizler için bir **Kod sekmesi** ve bir **Nitel sekme** ekler.

**MerQuR+'nın getirdikleri**

- **251 doğrulanmış şablon, 26 kategori:** her şablon yayımlanmış bir kaynakla, eşdeğer yordam varsa SAS ile karşılaştırıldı. Öne çıkanlar:
  - ekonometri ve finans: ARDL/NARDL, kırılmalı birim kök, eşikli regresyon ve eşikli VAR, kırılmalı eşbütünleşme, ikinci kuşak ve ek panel testleri, SFA, DEA, kesikli seçim, bulanık regresyon, koşullu aşırı değer VaR/ES, bootstrap DEA, getiri eğrisi, teknik göstergeler, iflas skorları, Merton temerrüt modeli, kredi skor kartı, Black–Litterman, opsiyon ve tahvil değerleme;
  - çok kriterli karar verme: TOPSIS, VIKOR, MABAC, EDAS, ARAS, COPRAS, WASPAS, MOORA, MARCOS, CoCoSo, GRA, SAW, CODAS ve PROMETHEE II ile sıralama; Entropi, CRITIC, SD, MEREC ve LOPCOW ağırlıkları; AHP, BWM, SWARA;
  - klinik: klinik tahmin modeli, cezalı Cox, RMST, çapraz geçiş, biyoeşdeğerlik;
  - orman ağacı ıslahı ve nicel genetik: orijin–döl denemesi, kalıtım derecesi ve genetik korelasyon, seleksiyon indeksleri, QST–FST, tohum bahçesinde çeşitlilik, klon ve çok lokasyonlu denemeler;
  - genetik ve filocoğrafya: dizi verisiyle AMOVA, MrBayes ile Bayesçi filogeni, DNA barkodlama, hizalama;
  - ekoloji: çevresel gradyan boyunca topluluk ağırlıklı ortalamalar (özellik CWM, satır/sütun/max permütasyon testleri), PERMANOVA ve yayılım (PERMDISP), doluluk modelleri;
  - zaman serisi ve tanı testleri: çok fraktallı DFA (MFDFA), fraktal boyut ve Hurst üssü kestiricileri, parametrik (binormal) ve ROC-GLM ROC, gruplara göre referans aralığı, küme örneklemesi;
  - metin: Reinert sınıflaması, LDA konu modeli, metin uygunluk analizi ve birlikte geçme ağı, sözcük sıklığı ve KWIC, sözlük analizi;
  - diğer: oran meta-analizi, RI-CLPM, dialel, karışım deneyleri, uzay-zaman krigingi.
- **Parametre ayarları penceresi:** yöntemin anlamlı bütün seçenekleri Değişkenler, Model, Seçenekler, Gelişmiş ve Çıktı sekmelerinde ayarlanabilir. Toplam 3877 parametre var. **Tamam ve çalıştır** analizi bu ayarlarla çalıştırır.
- **Nitel sekme:** görüşme ve belgeleri (TXT, DOCX, PDF, ODT, RTF, CSV, XLSX) `.mqn` projesinde kodlama; kod ağacı, notlar, öznitelikler, Boolean sorgu, Framework matrisi ve Joint Display; kodlayıcılar arası uyum (Cohen ve Fleiss κ, Krippendorff α, Gwet AC1, Light κ, sözcük birimli uyum, birimlendirme α) ve uzlaşma ekranı; sözcük sıklığı, n-gram, TF-IDF, KWIC ve sözlük analizi (Türkçe ön işleme); sözcük ve kodların uygunluk analizi ve birlikte geçme ağları. Sonuçlar R ile karşılaştırıldı.
- **REFI-QDA değişimi:** projeler (`.qdpx`) ve kod kitapları (`.qdc`) içe ve dışa aktarılır; böylece çalışma başka nitel analiz programlarına taşınabilir ya da onlardan alınabilir. Standardın taşıyamadığı bilgiler raporda listelenir.
- **MrBayes 3.2.9 birlikte gelir:** Bayesçi filogeni ek kurulum gerektirmez.
- **Yazılım ve atıflar:** her koşuda MerQuR+, R/Python ve kullanılan paketler sürümleri ve resmî atıflarıyla listelenir; makalenin yöntem bölümüne doğrudan yapıştırılabilir. `.mqs` betiği farklı paket sürümleriyle yeniden çalıştırılırsa uyarı verilir.
- **Kod sekmesi:** gömülü Python 3.13, bilgisayardaki R 4.5.x; `mq` modülüyle MerQur motorları koddan çağrılır.
- **Veriniz bilgisayarınızda kalır:** yorumlar ve raporlar yerelde, kural tabanlı üretilir; program hiçbir veriyi dışarı göndermez.
- MerQur ile **yan yana** kurulur.

**Sistem gereksinimleri:** Windows 10/11 64 bit, yaklaşık 1.5 GB disk. R şablonları (251'in 221'i) için R 4.3 ya da üstü gerekir; kurulum programı R'yi, Rtools'u ve şablonların kullandığı R paketlerini indirip kurabilir (internet bağlantısı gerekir; atlanabilir). Program yalnız **Yardım → Güncellemeleri Denetle** dediğinizde ağa çıkar ve hiçbir veri göndermez.

**Kurulum ve güncelleme:** [Son sürümden](https://github.com/omerorucu/merqurplus/releases/latest) `MerQuRPlus-4.2.0-windows-x64-Setup.exe` indirilir ve çalıştırılır. Yeni sürüm mevcut kurulumun üzerine kurulur; ayarlar ve şablonlar korunur.

**Kullanım koşulları:** MerQuR+ ücretsizdir; herkes kayıt olmadan kurup kullanabilir. **Ticari kullanım yazılı izne bağlıdır** (kullanıcı sözleşmesi, Madde 6). Kaynak kod kapalıdır; ücretsiz olmak açık kaynak anlamına gelmez. Dağıtım yetkili dağıtıcı **Sekizgen Academy** aracılığıyla yapılır.
Ticari kullanım izni için: [info@sekizgenacademy.com](mailto:info@sekizgenacademy.com) · [sekizgenacademy.com](https://sekizgenacademy.com) · Sözleşme: [EULA-MerQuRPlus-TR.md](EULA-MerQuRPlus-TR.md)

**Üçüncü taraf yazılım:** MrBayes 3.2.9 (GNU GPL v3) ayrı bir program olarak birlikte gelir; değiştirilmemiş kaynak kodu kurulum klasöründedir.

**Atıf:** Örücü, Ö. K. (2026). *MerQuR+: Bütünleşik Akademik Veri Analizi ve Raporlama Platformu* (Sürüm 4.2.0; temel sürüm 3.2.0) [Bilgisayar yazılımı]. https://doi.org/10.53463/merqur.2026001 — Sonuçlardaki "Yazılım ve atıflar" bölümünde listelenen paketlere de atıf yapılması rica olunur.

</details>

---

<div align="center">
<sub>© 2026 Ömer K. Örücü · All rights reserved · Eser Sicil No 2026/18517</sub>
</div>
