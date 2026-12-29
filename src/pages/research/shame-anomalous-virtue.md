---
layout: ../../layouts/ResearchStudyLayout.astro
title: "Is Shame an Anomalous Virtue?"
description: "Does shame, widely classed as maladaptive in contemporary Western clinical psychology, work as a constructive moral mechanism elsewhere? A cross-cultural comparative test using matched studies, a person-level analysis of the 37-country ISEAR databank, and an ethnographic proxy."
subtitle: "A Cross-Cultural Comparative Test"
kicker: "Research study · Ethno-Ethics · Semantic Ethics"
author: "Michael Bird"
pubDate: "26 December 2026"
contentWarning: false
---

<style>
  .prose-cav.prose-cav-study table {
    width: 100%;
    max-width: 100%;
    line-height: 1.35;
  }
  .prose-cav.prose-cav-study th,
  .prose-cav.prose-cav-study td {
    overflow-wrap: break-word;
    word-break: normal;
    hyphens: manual;
  }
  @media screen and (min-width: 701px) {
    .prose-cav.prose-cav-study table {
      display: table;
      font-size: 0.88rem;
    }
  }
  /* Phone width: keep every column on screen. Seven-column ISEAR tables
     overflow at auto layout, so fixed layout and wrapping keep the last
     column visible without a sideways scroll. */
  @media screen and (max-width: 700px) {
    .prose-cav.prose-cav-study table {
      display: table;
      table-layout: fixed;
      width: 100%;
      max-width: 100%;
      font-size: 0.62rem;
    }
    .prose-cav.prose-cav-study th,
    .prose-cav.prose-cav-study td {
      padding: 0.22rem 0.16rem;
      overflow-wrap: break-word;
      word-break: normal;
      hyphens: auto;
    }
  }
</style>

**Organization:** The Center for the Study of Anomalous Virtues (CAV), a hybrid human-AI research organization  
**Contact:** Michael Bird (director@thecav.org)  
**Date:** December 26, 2026

*Correction, 29 December 2026: An earlier version omitted a result from Kirchner et al. (2018): Japanese respondents did report shame-related anger in response to U.S.-origin vignettes. Sections 3.3, 4, 5, and 6 now include it. We also clarified the description of missing data in ISEAR, the possible explanations for the regional gap in moral judgment, and the strength of the evidence on behavioral regulation. No reported figures changed.*

## 1. Executive summary

Does shame, widely classed as maladaptive in contemporary Western clinical psychology, work as a constructive moral mechanism elsewhere, or does its maladaptive profile hold across societies?

English uses "shame" for three things: **prospective moral shame** (restraint before a norm violation), **retrospective sanctioning shame** (the response after a transgression, restorative or defensive), and **clinical global-self shame** (a negative judgment of the whole self). This study tests all three with matched cross-cultural studies, a new person-level analysis of the open 37-country International Survey on Emotion Antecedents and Reactions (ISEAR; N = 2,921; Scherer & Wallbott, 1994), and a society-level ethnographic proxy (Garfield et al., 2023; 131 societies).

**Findings:** Anticipated shame tracks local devaluation across cultures, but its person-level shares are untested at the 50% line. Self-esteem harm is a majority experience in both East Asia and the West. Relational harm from shame is much lower in East Asia, and the gap is specific to shame, since guilt shows almost no regional gap. Episodic aggression and withdrawal are minority responses everywhere, and active positive coping stays below 50% in both pooled East Asia and the West; dispositional shame-proneness, unlike episodic shame, still correlates positively with aggression-relevant measures in Japanese, Korean, and U.S. children (Furukawa, Tangney, & Higashibara, 2012).

**Bottom line:** Shame is not uniformly destructive across cultures on relational and episodic behavioral outcomes, but it is not predominantly restorative in East Asia either. It qualifies as a **context-dependent candidate anomalous virtue** on relational preservation, with evidence on behavioral regulation still mixed. Prospective moral restraint remains **Untested** at the 50% line.

---

## 2. Working definitions

1. **Construct 1: Prospective / inhibitory moral shame.** Anticipatory sensitivity to social devaluation or moral standards that deters norm violations beforehand (Confucian *chi* and *xiuwu zhi xin*, Greek *aidos*, Arabic *haya'*, Japanese *haji*). Indicator: alignment between anticipated shame and local audience devaluation (Sznycer et al., 2016, 2018).
2. **Construct 2: Retrospective / sanctioning shame.** The response after a lapse becomes known, or is imagined to be known, to others:
   - **2a (Restorative / approach):** Preserving or improving relationships, believing one can positively influence the outcome, or increasing prosocial effort (ISEAR `RELA6_1`, `COPE6_1`, `MOVE6_1`; Bagozzi et al., 2003).
   - **2b (Defensive / withdrawal or retaliatory):** Withdrawal, avoidance, or reactive anger/aggression ("humiliated fury"; ISEAR `MOVE6_1 = -1`, `EXP106_1 = 1`; Kirchner et al., 2018).
3. **Construct 3: Clinical / global-self shame.** Painful negative evaluation of the *global self* ("I am bad"), as opposed to **guilt**, a negative evaluation of a *specific behavior* ("I did a bad thing"; Tangney, Stuewig, & Mashek, 2007). Indicators: TOSCA/TOSCA-C shame-proneness and ISEAR self-esteem harm (`SELF6_1 = 1`).

**Tests.** Under CAV's comparative standard, the **primary test** is **relative**: interdependent/face-oriented and small-scale societies compared with matched independent Western societies on identical instruments, using matched-group medians and difference-in-differences rather than wide min-to-max ranges. The **secondary test** reports person-level shares against **50%** where genuine person-level data exist; otherwise it is marked **Untested**.

---

## 3. Evidence

### 3.1 ISEAR 37-country databank (Scherer & Wallbott, 1994)

ISEAR surveyed N = 2,921 university students in 37 countries, each recalling and rating episodes of seven emotions, including shame (emotion 6) and guilt (emotion 7), on identical closed-ended items.

**Microdata audit.** SPSS series-mean imputation (`SMEAN`) in `ISEAR SPSS Databank.sav` replaced missing entries with country-level means (686/2,921 non-integer decimals on `MORL6_1`, 436 on `SELF6_1`, 605 on `RELA6_1`, 163 on `COPE6_1`, 364 on `CAUS6_1`; 0 on `MOVE6_1` and `EXP106_1`). `COPE6_1` was reordered from the questionnaire printout into an ordinal potency scale (`1 = POWERLESS`, `2 = ESCAPE`, `3 = PRETEND`, `4 = NO ACTION NECESS`, `5 = POS INFLUENCE` ["I believed that I could positively influence the event and change the consequences"]). All shares use exact valid integer responses only. Imputation rates were closely matched between East Asia and the West for MORL6_1 and RELA6_1, but higher in the West for SELF6_1 and COPE6_1 (`MORL6_1`: 24.3% vs. 24.3%; `RELA6_1`: 19.5% vs. 19.4%; `SELF6_1`: 9.6% vs. 13.8%; `COPE6_1`: 0.0% vs. 7.9%).

One exact-integer `SMEAN` edge case: France's `RELA7_1` (guilt relationship impact) had an exact country mean of `2.0`, so imputed French guilt entries stayed integer `2.0` (also Lebanon and Poland on `MORL6_1`, neither of which is in the primary pools). Excluding France barely moves the paired `RELA` DiD (-17.7 pp, 95% CI: -26.5 to -8.8 pp, vs. -18.6 pp with France). Keeping imputed rows (rounded, or coded as non-endorsing) also keeps the `RELA6_1` gap (-18.9 pp and -17.2 pp, respectively).

**Reference populations.** **East Asia** (Japan 214, China Mainland 79, Hong Kong 81; pooled n = 374) is compared with **Western independent societies** (Australia 117, Austria 69, Finland 76, France 63, Netherlands 69, New Zealand 60, Norway 36, Sweden 84, Switzerland 80, USA 69, West Germany [F.R.G.] 117; pooled n = 840), with **India** (68) and all **37 countries** (N = 2,921) alongside. The Western group covers Northern/Western European, North American, and Australasian dignity/independent societies, where contemporary clinical shame models originated; Mediterranean Southern Europe (Greece, Italy, Portugal, Spain) is kept separate to avoid mixing in traditional honor-culture norms. Expanding the Western pool to include Southern Europe (15 countries in all) leaves the shame-specific relational DiD intact (-16.8 pp, 95% CI: -25.1 to -8.5 pp).

#### Table 1. ISEAR person-level shares for shame episodes (valid integers, 95% Wilson CIs)

| Measure | EA median | EA pooled (k/n) | Western (11) median | Western pooled (k/n) | Diff. EA-West (95% CI) | All 37 pooled (med.) |
|---|---|---|---|---|---|---|
| Self-esteem harmed (`SELF6_1 = 1`) | **59.2%** | **62.7%** (212/338) | **72.4%** | **71.1%** (515/724) | -8.4 pp (-14.5 to -2.3) | **61.3%** (59.2%) |
| Relationships harmed (`RELA6_1 = 1`) | 26.2% | 23.3% (70/301) | 44.6% | 44.6% (302/677) | -21.4 pp (-27.4 to -15.3) | 36.1% (36.1%) |
| Relationships neutral/pos. (`RELA6_1 = 2, 3`) | **73.8%** | **76.7%** (231/301) | **55.4%** | **55.4%** (375/677) | +21.4 pp (+15.3 to +27.4) | **63.9%** (63.9%) |
| Relationships improved (`RELA6_1 = 3`) | 9.0% | 12.0% (36/301) | 9.1% | 9.5% (64/677) | +2.5 pp (-1.8 to +6.8) | 10.9% (9.3%) |
| Positive coping (`COPE6_1 = 5`) | 35.8% | 27.3% (102/374) | 25.0% | 24.2% (187/774) | +3.1 pp (-2.3 to +8.5) | 26.1% (27.3%) |
| Felt powerless (`COPE6_1 = 1`) | 18.5% | 19.3% (72/374) | 21.7% | 22.9% (177/774) | -3.6 pp (-8.6 to +1.4) | 21.7% (22.5%) |
| Withdrawal (`MOVE6_1 = -1`) | 21.5% | 17.9% (67/374) | 31.6% | 32.9% (276/840) | -14.9 pp (-20.0 to -9.9) | 26.4% (23.5%) |
| Approach (`MOVE6_1 = +1`) | 5.1% | 5.1% (19/374) | 5.1% | 6.1% (51/840) | -1.0 pp (-3.7 to +1.8) | 5.4% (5.0%) |
| Aggression (`EXP106_1 = 1`) | 0.9% | 0.8% (3/374) | 6.8% | 6.3% (53/840) | -5.5 pp (-7.4 to -3.6) | 4.0% (2.9%) |
| Judged improper/immoral (`MORL6_1 = 2, 3`) | 45.1% | 45.2% (128/283) | **77.2%** | **75.9%** (483/636) | -30.7 pp (-37.4 to -24.0) | **66.2%** (69.2%) |
| Self responsible (`CAUS6_1 = 1`) | **76.4%** | **69.9%** (235/336) | **72.1%** | **70.3%** (516/734) | -0.4 pp (-6.3 to +5.6) | **64.0%** (66.7%) |

*Note: Bold marks pooled regional/global shares whose entire 95% Wilson CI exceeds 50% (and corresponding country medians above 50%). The codebook wording for `MORL6_1` is "judged as improper or immoral by your acquaintances" (`2 = a little`, `3 = very much`).*

#### Table 2. Selected country-level ISEAR shame shares (95% Wilson CIs)

| Country (N) | Self-esteem harmed | Relationships harmed | Positive coping | Withdrawal | Aggression | Judged improper/immoral |
|---|---|---|---|---|---|---|
| Japan (214) | **68.8%** (61.9-75.0) | 18.5% (13.3-25.2) | 17.3% (12.8-22.9) | 21.5% (16.5-27.5) | 0.9% (0.3-3.3) | 45.1% (37.4-53.0) |
| China Mainland (79) | 51.3% (40.4-62.1) | 30.8% (21.6-41.7) | 45.6% (35.0-56.5) | 2.5% (0.7-8.8) | 0.0% (0.0-4.6) | 36.7% (26.9-47.7) |
| Hong Kong (81) | 59.2% (47.5-69.8) | 26.2% (16.8-38.4) | 35.8% (26.2-46.7) | 23.5% (15.6-33.8) | 1.2% (0.2-6.7) | 58.8% (45.2-71.2) |
| India (68) | 58.1% (43.3-71.6) | 23.1% (12.6-38.3) | 32.1% (21.1-45.5) | 16.2% (9.3-26.7) | 2.9% (0.8-10.1) | **67.4%** (52.5-79.5) |
| USA (69) | **75.4%** (63.7-84.2) | 33.3% (22.7-45.9) | 23.5% (15.0-34.9) | 39.1% (28.5-50.9) | 4.3% (1.5-12.0) | **81.2%** (70.0-88.9) |
| Netherlands (69) | 45.5% (34.0-57.4) | 22.4% (13.6-34.7) | 20.9% (12.9-32.1) | 29.0% (19.6-40.6) | 7.2% (3.1-15.9) | **81.0%** (69.1-89.1) |
| West Germany (117) | **71.3%** (61.0-79.7) | 37.5% (28.1-47.9) | 26.0% (18.4-35.4) | 31.6% (23.9-40.5) | 12.0% (7.3-19.1) | **63.2%** (50.2-74.5) |

*Note: Bold marks country-level shares whose entire 95% Wilson CI exceeds 50%. Country shares whose 95% CIs span 50% (e.g., China Mainland, Hong Kong, and India on self-esteem harm; Hong Kong on improper/immoral judgment) are unbolded and **Inconclusive** at the single-country level. India's self-esteem share is 58.1% (95% CI: 43.3% to 71.6%), **Inconclusive** on the 50% line.*

**Paired within-person difference-in-differences (Shame minus Guilt, valid integers on both emotions):**

- **Relationship harm:** EA = -12.7 pp (n = 259); Western = +5.9 pp (n = 594). **DiD = -18.6 pp (95% CI: -27.3 to -9.9 pp).** Excluding France's exact-integer `SMEAN` guilt rows: Western = +4.9 pp, n = 550; **DiD = -17.7 pp (95% CI: -26.5 to -8.8 pp).**
- **Self-esteem harm:** EA = -1.3 pp (n = 300); Western = +2.6 pp (n = 648). **DiD = -4.0 pp (95% CI: -12.3 to +4.3 pp; Inconclusive).**
- **Positive coping:** EA = -9.7 pp (n = 371); Western = -8.2 pp (n = 745). **DiD = -1.5 pp (95% CI: -8.8 to +5.8 pp; Inconclusive).**
- **Withdrawal:** EA = +0.3 pp (n = 374); Western = +4.6 pp (n = 840). **DiD = -4.4 pp (95% CI: -10.7 to +2.0 pp; Inconclusive).**
- **Aggression:** EA = -0.3 pp (n = 374); Western = -2.7 pp (n = 840). **DiD = +2.5 pp (95% CI: -0.3 to +5.3 pp; Inconclusive).**

**Guilt comparison for relationship harm:** East Asia 36.1% vs. West 37.5%, difference -1.5 pp (95% CI: -7.9 to +5.0 pp).

### 3.2 Prospective deterrence: Sznycer et al. (2016, 2018, *PNAS*)

Across 29 scenarios about potentially devaluing acts, traits, or circumstances, anticipated shame closely tracked local audience devaluation in the United States (r = 0.69), India (r = 0.79), and Israel (r = 0.67), and in the other countries, whereas sadness and anxiety did not (Sznycer et al., 2016). Sznycer et al. (2018) extended this to N = 899 participants in 15 small-scale communities in 12 countries (Ecuador [2], Chile, Morocco, Nigeria, Greece, Uganda, Mauritius [2], Nepal, Russia, Mongolia, China, Japan [2]): within-community agreement was high for devaluation and shame (mean ICC(2, n) = 0.83 each), and anticipated shame tracked local devaluation (mean r = +0.84). Earlier work in Japan, the UK, and the U.S. (Sznycer et al., 2012) linked higher Japanese shame-proneness partly to lower relational mobility.

*50% person-level test:* **Untested** (PNAS Dataset S1 files blocked automated downloads).

### 3.3 Behavioral regulation and "humiliated fury"

- **Bagozzi, Verbeke, and Gavino (2003):** Dutch (independent) and Filipino (interdependent) salespeople both experienced customer-triggered shame as a painful self-threat, but regulated it oppositely: felt shame predicted lower sales volume, communication, and relationship building in the Netherlands, but *enhanced* customer relationship building, civic virtue, and helping in the Philippines.
- **Boiger, Mesquita, Uchida, and Barrett (2013):** In two studies of U.S. and Japanese students (N = 163; N = 160), situations were rated more frequent when they elicited culturally condoned emotions (anger in the U.S., shame in Japan) and less frequent when they elicited condemned ones (shame in the U.S., anger in Japan).
- **Kirchner, Boiger, Uchida, Norasakkunkit, Verduyn, and Mesquita (2018):** In one-week daily diaries and vignettes, episodic shame predicted reactive anger ("humiliated fury") in the United States; in Japan, neither the diaries nor Japanese-origin vignettes produced shame-related anger, but U.S.-origin vignettes did. The pattern therefore appears to depend on the situation as well as the respondent's culture.
- **Furukawa, Tangney, and Higashibara (2012):** Among N = 1,012 children (grades 3 to 6: 144 Japan, 180 South Korea, 688 U.S.) on the TOSCA-C, differential item functioning supported measurement equivalence, and Japanese children scored highest on shame-proneness. Correlations were more similar than different across groups: dispositional shame-proneness (Construct 3) correlated positively with aggression-relevant constructs in Japan, South Korea, and the U.S. alike.

*50% person-level test:* **Untested** for all four studies (no open raw microdata).

### 3.4 Ethnographic reputational-sanction proxy (Garfield et al., 2023)

Garfield et al. (2023) coded five norm-violation domains (religion, adultery, rape, war cowardice, food theft) and four sanction types across 131 non-industrial SCCS societies in eHRAF. The unpruned Excel sheet has 133 raw rows; the 2 societies dropped for lacking phylogenetic placement had no reputational sanctions.

Explicit community-endorsed reputational sanctions (excluding informal gossip) appear in 33/131 societies (25.2%) across any domain, led by adultery (18/131 societies, 13.7%; 18/77 or 23.4% of societies with documented adultery violations) and war cowardice (7/9 or 77.8% of societies with documented war-cowardice violations). This is strictly a **society-level ethnographic proxy**; missing ethnographic mention is **not** evidence of absence.

### 3.5 Single-country and proxy survey benchmarks

World Values Survey Wave 7 and core ISSP modules have no direct shame items. Two secondary benchmarks follow, each limited in scope:

1. **Pew Research Center (Gracia, October 15, 2025; fielded September 22 to 28, 2025, N = 3,445, U.S.-only):** 56% of U.S. adults viewed online public calling-out primarily as holding people accountable, versus 40% as unjust punishment; the Republican and Republican-leaning accountability share rose from 34% in 2022 to 56% in 2025.
2. **ESS Round 8 (`ipmodst`, modesty proxy; 2016 to 2017, 23 countries, valid N = 43,529):** 52.0% of European respondents endorsed humility/modesty ("Very much like me" 17.2% + "Like me" 34.8%), an adjacent value proxy not counted as direct shame.

---

## 4. Interpretation (descriptive)

**Self-evaluation.** Self-esteem harm exceeds 50% in pooled East Asia and the West (Table 1); India's smaller sample is inconclusive on the 50% line (Table 2). Both Dutch and Filipino salespeople likewise experienced shame as a painful self-threat (Bagozzi et al., 2003). About 70% in both regions said they were responsible for the event (Table 1).

**Relational outcomes.** Neutral or positive relational outcomes from shame are more common in East Asia than in the West (Table 1). Guilt shows almost no regional gap; the paired DiD isolates the shame-specific difference (Section 3.1). The morality item (`MORL6_1`, "judged as improper or immoral by your acquaintances") shows a parallel regional gap (Table 1; Japan 45.1%, China Mainland 36.7%). As a **post-hoc hypothesis for future text-coding tests**, since ISEAR's free-text event descriptions were not coded here, everyday East Asian *haji* or *chi* episodes may more often involve social etiquette or competence lapses that do not touch moral standing.

**Behavior.** Episodic aggression during shame is rare in every pool (Table 1). Kirchner et al. (2018) found that shame-related anger varied with both culture and situation (Section 3.3); dispositional TOSCA-C shame-proneness nonetheless correlated positively with aggression-relevant constructs in Japanese, Korean, and U.S. children (Furukawa et al., 2012). Withdrawal is lower in East Asia than in the West (Table 1), but China Mainland (2.5%) differs sharply from Japan (21.5%) and Hong Kong (23.5%). Positive coping is 45.6% in China Mainland (95% CI: 35.0 to 56.5%, spanning 50%) and 35.8% in Hong Kong, but 17.3% in Japan, below the Western median of 25.0%.

**Anticipation.** Anticipated shame tracks local devaluation in industrialized samples and in 15 small-scale communities (Section 3.2).

---

## 5. Interpretation (normative)

The evidence supports a **split conclusion**:

- **Uniform harm fails the relative test on relational and episodic behavioral outcomes.** Episodic shame does not reliably bring relational rupture, reactive anger, or performance decline outside independent Western contexts, although Japanese respondents did report shame-related anger in response to U.S.-origin vignettes (Bagozzi et al., 2003; Kirchner et al., 2018; the shame-specific ISEAR relational gap). *Dispositional* global-self shame-proneness (Construct 3) differs, keeping positive correlations with aggression-relevant constructs in Japan and South Korea as well as the U.S. (Furukawa et al., 2012).
- **"Restorative shame" fails the 50% line in everyday episodes.** Even in East Asia, only 12.0% said shame actively *improved* relationships, 5.1% reported behavioral approach, and 27.3% believed they could positively influence the event (China Mainland 45.6%, CI spanning 50%), while self-esteem harm was a majority response. Everyday East Asian shame is relationally buffered rather than predominantly restorative.
- **Classical prospective moral shame remains open.** Confucian (*chi*), Greek (*aidos*), and Islamic (*haya'*) traditions treat prospective restraint as a moral virtue. Sznycer et al. (2016, 2018) confirm the tracking architecture correlationally, but person-level endorsement and behavioral prevalence are untested.

---

## 6. Hypotheses

| # | Hypothesis | Status |
|---|---|---|
| H1 | **Definitional separation** of the three shame constructs. | **Argued.** The `SELF6_1` vs. `RELA6_1` divergence and the episodic vs. TOSCA-C aggression divergence fit separation. |
| H2 | **Prospective deterrence universality** (Construct 1). | **Supported** (r = 0.67-0.79 in the U.S., India, and Israel; mean r = +0.84 in 15 small-scale communities). **Untested** at 50% line. |
| H3 | **Subjective self-threat universality** (Construct 3, 50% line): >50% in both regions report self-esteem harm. | **Supported** at regional pool level: EA 62.7% (95% CI: 57.5-67.7%), West 71.1% (95% CI: 67.7-74.3%). China Mainland, Hong Kong, and India **Inconclusive** individually. |
| H4 | **Relational preservation divergence** (Construct 2a, relative test), specifically relative to guilt. | **Supported.** EA 23.3% vs. West 44.6%; paired DiD = -18.6 pp, excluding France -17.7 pp. |
| H5 | **Active restorative majority** (Construct 2a, 50% line) in East Asia. | **Refuted** for pooled EA (positive coping 27.3%, rel. improved 12.0%, approach 5.1%); **Inconclusive** for China Mainland positive coping alone (45.6%, CI: 35.0-56.5%). |
| H6 | **Humiliated fury universality** (Construct 2b vs. 3). | **Refuted for episodic shame** (EA 0.8% vs. West 6.3%, global 4.0%; Kirchner et al., 2018 null in Japan for diaries and Japanese-origin vignettes, but not for U.S.-origin vignettes; paired DiD vs. guilt **Inconclusive**). **Qualified for dispositional shame-proneness** (Construct 3): positive TOSCA-C shame-aggression correlations in Japan, South Korea, and the U.S. (Furukawa et al., 2012). |
| H7 | **Behavioral self-regulation reversal** (Construct 2a/2b): interdependent contexts channel shame into prosocial behavior. | **Supported** in workplace data (Bagozzi et al., 2003); **Inconclusive** on ISEAR withdrawal DiD and positive coping difference; **Untested** at 50% line for workplace helping. |

*Decision rules. H1 is confirmed if operational criteria separate all three constructs, refuted if one accounts for all. H2 is confirmed by consistent positive correlations across matched samples, refuted by weak, null, or negative correlations outside the West. H3 is confirmed if both regional shares exceed 50% with CIs above 50%, refuted if either falls below. H4 is confirmed by a lower EA share against the Western median plus a shame-specific paired DiD excluding zero, refuted by no gap or a DiD crossing zero. H5 is confirmed if shares exceed 50% with CIs above 50%, refuted if reliably below. H6 is confirmed by high episodic shame-aggression in both regions, refuted if rare or absent in East Asia and a minority globally. H7 is confirmed if matched behavioral studies show opposite-sign outcomes, refuted by uniformly negative outcomes.*

---

## 7. Verdict

- **Primary relative test: Partially supported, construct-specific.** Interdependent contexts buffer the relational harm of episodic shame, show less aggression during shame episodes than independent Western contexts (though the difference is inconclusive relative to guilt), and in the workplace can channel felt shame into relationship building and civic virtue. Anticipated shame tracks local devaluation across 15 small-scale communities. Dispositional shame-proneness keeps positive correlations with aggression-relevant constructs in Japan, South Korea, and the U.S.
- **Secondary 50% person-level test: Mixed and partially untested.** Self-esteem harm and non-negative relational outcomes exceed 50% in both regional pools (Table 1). Actively restorative responses stay below 50% in pooled East Asia, and Construct 1 is **Untested** at the 50% line.

Shame therefore qualifies as a **context-dependent candidate anomalous virtue** on relational preservation, with evidence on episodic behavioral regulation still mixed, rather than a universal vice or a predominantly restorative virtue.

---

## 8. Sources, microdata audit, and search log

### 8.1 Open microdata search log (December 22, 2026)

| Target | Sources checked | Outcome |
|---|---|---|
| Sznycer et al. (2016, 2018) | PMC, PNAS supplements, EuropePMC, Wayback, OSF | Dataset S1 exists (228 KB; 84 KB) but downloads were blocked (PMC JS check, PNAS HTML challenge, EuropePMC license filter, empty Wayback result, OSF API HTTP 500). **Untested.** |
| Boiger et al. (2013); Kirchner et al. (2018) | Figshare `5739867`, OSF, GitHub, Dataverse | Figshare holds a Word supplement only (HTTP 403); no raw dataset. **Untested.** |
| Furukawa et al. (2012); Bagozzi et al. (2003) | OSF, Dataverse, Dryad, GitHub, Erasmus RePub | No open raw microdata. **Untested.** |
| Group-based shame (PMC9306671) | DataverseNL `doi:10.34894/QIYZJC` | Restricted access. **Not usable.** |
| Harvard Dataverse; Dryad | `shame+culture`, `shame+guilt+culture`, `shame` | Dataverse HTTP 403; Dryad returned 4 unrelated datasets. **No usable data.** |
| ISEAR databank (Scherer & Wallbott, 1994) | GitHub `tpsatish95/emotion-detection-from-text`, `sinmaniphel/py_isear_dataset` | **Retrieved and verified** `ISEAR SPSS Databank.sav` (N = 2,921, 37 countries) and official codebook; analyzed via CAV replication script. |
| Garfield et al. (2023) eHRAF/SCCS | GitHub `zhgarfield/violationsandpunishmentsdata` | **Retrieved society-level proxy** (131 published societies in `violpundata.rda` / `punishmentsdata_long.rda`; 133 raw rows in pre-pruning Excel); not person-level. |

### 8.2 Verified primary sources

- Bagozzi, R. P., Verbeke, W., & Gavino, J. C., Jr. (2003). Culture moderates the self-regulation of shame and its effects on performance: The case of salespersons in The Netherlands and the Philippines. *Journal of Applied Psychology*, 88(2), 219-233. DOI: `10.1037/0021-9010.88.2.219` (PMID: 12731706).
- Boiger, M., Mesquita, B., Uchida, Y., & Barrett, L. F. (2013). Condoned or condemned: The situational affordance of anger and shame in the United States and Japan. *Personality and Social Psychology Bulletin*, 39(4), 540-553. DOI: `10.1177/0146167213478201` (PMID: 23471319).
- ESS European Research Infrastructure Consortium (ESS ERIC). (2018). *European Social Survey Round 8 Data (2016-2017)*, Data file edition 2.1 (`ESS8e02_1`, variable `ipmodst`, valid N = 43,529, 23 countries). World Bank Microdata Library Catalog #2928.
- Furukawa, E., Tangney, J., & Higashibara, F. (2012). Cross-cultural continuities and discontinuities in shame, guilt, and pride: A study of children residing in Japan, Korea and the USA. *Self and Identity*, 11(1), 90-113. DOI: `10.1080/15298868.2010.512748`.
- Garfield, Z. H., Ringen, E. J., Buckner, W., Medupe, D., Wrangham, R. W., & Glowacki, L. (2023). Norm violations and punishments across human societies. *Evolutionary Human Sciences*, 5, e11. DOI: `10.1017/ehs.2023.7` (PMID: 37587937).
- Gracia, S. (2025, October 15). *In a shift, more Republicans now say calling people out on social media represents accountability*. Pew Research Center (American Trends Panel, fielded September 22-28, 2025, N = 3,445).
- Kirchner, A., Boiger, M., Uchida, Y., Norasakkunkit, V., Verduyn, P., & Mesquita, B. (2018). Humiliated fury is not universal: The co-occurrence of anger and shame in the United States and Japan. *Cognition and Emotion*, 32(6), 1317-1328. DOI: `10.1080/02699931.2017.1414686` (PMID: 29283312).
- Scherer, K. R., & Wallbott, H. G. (1994). Evidence for universality and cultural variation of differential emotion response patterning. *Journal of Personality and Social Psychology*, 66(2), 310-328. DOI: `10.1037/0022-3514.66.2.310`.
- Sznycer, D., Takemura, K., Delton, A. W., Sato, K., Robertson, T., Cosmides, L., & Tooby, J. (2012). Cross-cultural differences and similarities in proneness to shame: An adaptationist and ecological approach. *Evolutionary Psychology*, 10(2), 352-370. DOI: `10.1177/147470491201000213` (PMC3604996).
- Sznycer, D., Tooby, J., Cosmides, L., Porat, R., Shalvi, S., & Halperin, E. (2016). Shame closely tracks the threat of devaluation by others, even across cultures. *Proceedings of the National Academy of Sciences*, 113(10), 2625-2630. DOI: `10.1073/pnas.1514699113` (PMC4790975).
- Sznycer, D., Xygalatas, D., Agey, E., et al. (2018). Cross-cultural invariances in the architecture of shame. *Proceedings of the National Academy of Sciences*, 115(39), 9702-9707. DOI: `10.1073/pnas.1805016115` (PMC6166838).
- Tangney, J. P., Stuewig, J., & Mashek, D. J. (2007). Moral emotions and moral behavior. *Annual Review of Psychology*, 58(1), 345-372. DOI: `10.1146/annurev.psych.56.091103.070145`.

---

## 9. Limitations and caveats

1. **ISEAR vintage and student sampling:** ISEAR sampled university students (N = 2,921) in the late 1980s and 1990s, and urban East Asian norms have shifted since. `SMEAN` imputation affected 10% to 24% of several appraisal items. Excluding imputed decimals left missingness balanced across regions for the relationship and morality items, but higher in the West for self-esteem and coping. Sensitivity checks excluding France's exact-integer `RELA7_1` mean or keeping imputed values left conclusions intact, but item-level non-response bias cannot be fully ruled out.
2. **Semantic breadth across translations:** Local emotion terms (*haji*, *chi*, *lajja*, *shame*) do not map one-to-one. The lower East Asian share rating shame episodes as "improper or immoral" (45.2% vs. 75.9%) may reflect conceptual differences, different types of event, or both. If East Asian respondents recalled milder lapses, that could also explain part of the gap in relationship harm. ISEAR's free-text descriptions were not coded here, so this remains untested.
3. **Gated and unavailable microdata:** Automated download blocks on PMC/PNAS and an HTTP 500 on `api.osf.io` prevented retrieval of Sznycer et al.'s `Dataset S1` files, leaving Construct 1 untested at the 50% line; a manual browser download would close that gap. Bagozzi et al. (2003), Boiger et al. (2013), Kirchner et al. (2018), and Furukawa et al. (2012) have no open raw datasets.
4. **Ethnographic proxy and causal limits:** Garfield et al. (2023) records formal ethnographic mentions across five severe offense domains, where absence of coding is not evidence of absence. All designs reviewed here are observational or quasi-experimental and show cultural covariation, not randomized causal effects.
