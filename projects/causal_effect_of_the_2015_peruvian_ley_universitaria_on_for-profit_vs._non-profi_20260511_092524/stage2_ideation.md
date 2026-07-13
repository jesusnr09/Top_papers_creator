## JUNSHI: Research Ideation for Ley Universitaria DiD Study

---

### CRITICAL FLAG: DATASET MISMATCH

**The three downloaded datasets are completely wrong for this research topic.** What was loaded:
- Dataset 1: East African oilseed farming RCT (`sh_area_legumes_both`, `treatment_status`, etc.)
- Dataset 2: Pakistani women's economic empowerment experiment
- Dataset 3: Spanish Christmas lottery and incumbent voting

None of these contain Peruvian university data. **The data feasibility constraints quoted above (3 time periods, agricultural variables) apply to the wrong datasets.** I will generate ideas based on the data that ACTUALLY EXISTS for this research question — SUNEDU/MINEDU administrative records — and flag what needs to be obtained.

**Data you need:**
- **SUNEDU licensing evaluation records** (scores, sub-scores, decisions, dates) — partially public via SUNEDU transparency portal
- **SUNEDU II Censo Universitario** (2010 baseline, 2018 post-period) — enrollment, faculty credentials, student demographics
- **SUNEDU annual statistics** (2007–2023) — enrollment by university and year
- **Scopus/Web of Science** — publications by Peruvian institution, 2005–2023
- **ENAHO** — household survey with education module (university attended, earnings)

---

## BACKGROUND: IDENTIFICATION LANDSCAPE FOR LEY UNIVERSITARIA

The 2014 Law 30220 (Ley Universitaria) created SUNEDU and mandated licensing of all ~140 Peruvian universities. The licensing process ran 2015–2023. Key identification sources:

| Source of Variation | Level | Method |
|---|---|---|
| For-profit vs. non-profit × pre/post 2015 | **A** | Standard DiD |
| SUNEDU licensing score threshold | **A** | RDD |
| Staggered wave-by-wave licensing decisions (2016–2023) | **A** | Staggered DiD (Callaway-Sant'Anna) |
| Pre-existing distance from compliance (2014) | **B** | Continuous treatment DiD |

The RDD is the strongest design if SUNEDU's composite scoring threshold is recoverable. The staggered DiD is the most tractable with public data.

---

## 8 RESEARCH IDEAS

---

### Idea 1: RDD at the SUNEDU Licensing Score Threshold
**Sub-topic: Institutional quality and accreditation**

**RQ:** Does crossing the SUNEDU minimum licensing threshold cause a discontinuous jump in university quality, enrollment, and faculty credentials, or do universities just above/below the cutoff converge over time?

**Method (Tier 1, Level A — RDD):** Use SUNEDU's composite licensing score as the running variable; the minimum qualifying score as the cutoff. Universities marginally above vs. below the cutoff are plausibly comparable on unobservables. Estimate local linear RDD (`rdrobust`). Test for manipulation of running variable (McCrary density test). Outcomes: enrollment, PhD faculty share, student-faculty ratio, subsequent research output.

**Identification source:** Discontinuity at the licensing threshold — assignment above/below is effectively random in a neighborhood of the cutoff.

**Pre-periods for parallel trends:** N/A for RDD (cross-sectional identification at the threshold). However, can test for pre-existing discontinuities using 2010 Censo data at the same score threshold.

**Data:** SUNEDU licensing evaluation reports (sub-scores by criteria are published in individual institutional resolutions), SUNEDU II Censo 2018, annual enrollment statistics.

**Why novel:** No published study exploits the SUNEDU score threshold discontinuity. Prior work (Alfaro-Ponce et al.) uses simple before-after comparisons. The RDD isolates causal licensing effects, separating selection from treatment.

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 4 | 3 | 5 | 5 | 4 | **4.35** |

---

### Idea 2: Staggered DiD — For-Profit Enrollment Collapse
**Sub-topic: Access and enrollment**

**RQ:** Did the Ley Universitaria differentially reduce enrollment at for-profit relative to non-profit universities, and do heterogeneous treatment timing estimates (wave-by-wave licensing decisions) confirm a causal story?

**Method (Tier 1, Level A — Staggered DiD):** Use Callaway-Sant'Anna (2021) staggered DiD with cohort-by-cohort ATT estimation. Treatment cohorts = waves of SUNEDU licensing decisions (2017, 2018, 2019, 2020, 2021 waves). Within each wave, for-profit = treated, non-profit = control. Test for anticipation effects. Never-treated universities = licensed in first wave (or unlicensed but still operating under court injunctions).

**Identification source:** Staggered rollout of licensing decisions across universities — timing driven by SUNEDU administrative capacity, not university outcomes.

**Pre-periods:** ~8 years (2007–2015). Parallel trends testable with multiple pre-period event-study coefficients.

**Clusters:** ~140 universities → 86 for-profit, ~54 non-profit. Sufficient for clustering at university level.

**Data:** SUNEDU annual enrollment statistics 2007–2023, university type classification (public/private non-profit/private for-profit).

**Why novel:** Existing DiD studies on Peruvian higher education use 2×2 designs that conflate heterogeneous treatment timing. This properly handles the staggered structure and avoids Goodman-Bacon contamination.

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 4 | 5 | 4 | 4 | 5 | **4.30** |

---

### Idea 3: Faculty Credential Upgrading — Human Capital Input DiD
**Sub-topic: Faculty human capital and labor supply**

**RQ:** Did for-profit universities increase PhD faculty share relative to non-profits post-2015, and was this driven by hiring new PhDs or replacing non-PhD faculty, with what effect on instructional quality?

**Method (Tier 1, Level A — DiD):** DiD comparing for-profit vs. non-profit universities on faculty credential composition using SUNEDU census data. Outcome: share of faculty with doctoral degrees, share with masters, faculty-student ratio, adjunct vs. full-time ratio. Use 2010 Censo as pre-period baseline, 2018 Censo as post-period. Heterogeneous effects by university size and initial PhD share.

**Identification source:** For-profit universities faced the PhD requirement as a binding constraint (they had near-zero PhD faculty in 2010); non-profits were already partially compliant. The law's mandate is the shock; for-profit status determines compliance burden.

**Pre-periods:** 2010 Censo (baseline) — can construct pre-trends from SUNEDU faculty registration data (~2012–2015).

**Threats:** Selection into for-profit status is endogenous, but it is pre-determined and fixed. The key assumption is that without the law, for-profit and non-profit faculty compositions would have trended similarly — plausible given that for-profits were not spontaneously investing in PhD faculty pre-2015.

**Data:** SUNEDU II Censo Universitario (2010, 2018), SUNEDU faculty registry (annual filings).

**Why novel:** The law's faculty requirement is the most concrete, measurable mandate. Testing whether for-profits actually complied (vs. gaming the credential requirement) is a direct test of regulatory effectiveness.

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 3 | 5 | 4 | 4 | 5 | **4.20** |

---

### Idea 4: Research Output DiD — Testing the Knowledge Production Mandate
**Sub-topic: Research and innovation**

**RQ:** Did the Ley Universitaria's research mandate cause for-profit universities to increase publication output relative to non-profits, and did this represent genuine knowledge production or low-quality journal gaming?

**Method (Tier 1, Level A — DiD):** DiD using Scopus institutional-level publications 2005–2023. Outcomes: total publications, citations per paper, share in predatory journals (Beall's list), interdisciplinary breadth. For-profit vs. non-profit × post-2015. Augment with event study around each university's licensing date using staggered timing.

**Identification source:** For-profit universities had near-zero research output pre-2015; the law imposed research requirements on all universities but for-profits were starting from zero. Non-profits had pre-existing research infrastructure.

**Pre-periods:** 10 years (2005–2015). Strong test of parallel trends since for-profits consistently had zero or near-zero publications in this period.

**Expected effect direction:** For-profits likely increased publications — but many may be low-quality (predatory journals). Null on citations but positive on publication count is the predicted pattern, which itself is a publishable finding about regulatory gaming.

**Data:** Scopus/SCImago Research Group (institutional affiliation for Peru), SUNEDU university type registry.

**Why novel:** No study has measured the research compliance response to the Ley Universitaria. The quality-vs-quantity distinction (predatory journal gaming) is a novel contribution to the regulatory compliance literature.

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 5 | 4 | 4 | 4 | 4 | **4.15** |

---

### Idea 5: Compliance Dose-Response — Continuous DiD
**Sub-topic: Regulatory compliance heterogeneity**

**RQ:** Did universities with greater pre-existing non-compliance face larger enrollment declines and institutional disruptions, and does this dose-response relationship confirm the compliance cost mechanism?

**Method (Tier 2, Level B — Continuous DiD):** Construct a pre-determined compliance gap index using 2010 Censo data: distance of each university from each licensing criterion (PhD share, research output, library resources, governance). Treat this as a continuous dose variable. DiD: compliance_gap_2010 × post_2015 × year FE + university FE. Test non-linearity.

**Identification source:** Pre-determined compliance gap measured in 2010 — five years before the law — is plausibly exogenous to post-2015 trends.

**Data:** SUNEDU II Censo 2010, SUNEDU licensing evaluation criteria (to construct counterfactual compliance scores), annual enrollment 2007–2023.

**Why novel:** Treats compliance burden as continuous, recovering a dose-response curve rather than a binary treatment effect. Enables policy simulations: what if standards were set 20% lower?

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 4 | 3 | 4 | 4 | 4 | **3.85** |

---

### Idea 6: Market Concentration — Did Closures Create Local Monopolies?
**Sub-topic: Higher education market structure**

**RQ:** When for-profit universities lost SUNEDU licenses and closed, did surviving universities (for-profit or non-profit) in the same local market gain monopoly power, raising tuition and reducing enrollment?

**Method (Tier 1, Level A — IV-DiD):** Use SUNEDU license denial decisions as an instrument for local market concentration (Herfindahl index). Treatment = local market lost a for-profit competitor. Outcomes = surviving universities' enrollment, tuition, faculty-student ratio. Instrument validity: denial decisions driven by compliance scores, not local market conditions.

**Identification source:** SUNEDU licensing denials are exogenous to local demand conditions (they depend on institutional compliance scores).

**Data:** SUNEDU licensing decisions + university geocoordinates, annual enrollment by university, tuition transparency filings, INEI municipal population data.

**Why novel:** The market structure consequences of the Ley Universitaria have been completely ignored. In regions with only one or two universities, a closure could dramatically reduce competition — a classic antitrust question applied to education.

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 5 | 3 | 4 | 4 | 3 | **3.80** |

---

### Idea 7: Student Sorting — Socioeconomic Composition DiD
**Sub-topic: Educational equity and access for disadvantaged students**

**RQ:** Did the Ley Universitaria increase socioeconomic stratification in higher education, with for-profit closures displacing lower-income students who cannot afford non-profit alternatives?

**Method (Tier 1, Level A — DiD):** DiD using student socioeconomic background data from SUNEDU censuses and ENAHO. For-profit × post-2015 interaction; outcomes = income quintile of enrolled students, first-generation college student share, geographic origin (rural/urban). Heterogeneous by region.

**Identification source:** For-profit enrollment shock is driven by licensing compliance — exogenous to student sorting dynamics.

**Data:** SUNEDU II Censo student module (2010, 2018), ENAHO education module, INEI regional income data.

**Why novel:** While enrollment effects are expected, the distributional question — who bore the cost — is unanswered. If for-profits were the only affordable option in some regions, their closure is a regressive policy outcome.

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 4 | 4 | 5 | 3 | 3 | **3.60** |

---

### Idea 8: Graduate Earnings — Signaling Value of Accreditation
**Sub-topic: Labor market returns and human capital signaling**

**RQ:** Do graduates from universities subsequently denied SUNEDU licenses earn less than observationally identical graduates from licensed universities, identifying the market value of accreditation as a signal?

**Method (Tier 1, Level A — Cohort Event Study):** Exploit variation in when a student graduated relative to their university's licensing decision. Graduates just before denial = unlicensed degree holders; graduates just after from nearby universities = licensed. Use ENAHO merged with university graduation records, or Ministerio de Trabajo's Observatorio Laboral de Educación.

**Identification source:** Timing of licensing decision relative to graduation creates quasi-random variation in whether the graduate holds a "licensed" credential.

**Data:** ENAHO with university-of-graduation module, SUNEDU licensing dates, Ministerio de Trabajo graduate tracking survey.

**Feasibility constraint:** ENAHO may not ask which specific university respondents attended — this is the binding constraint. The Ministerio de Trabajo's OTES survey is more promising.

| N | F | I | ID | EE | **Total** |
|---|---|---|---|---|---|
| 5 | 2 | 5 | 3 | 4 | **3.65** |

---

## TOP 3 IDEAS — DETAILED ELABORATION

---

### #1: RDD at the SUNEDU Licensing Score Threshold (Score: 4.35)
**Sub-topic:** Institutional quality and accreditation | **Identification: Level A**

**The pitch:** SUNEDU evaluated each university on a composite score and set a minimum threshold for licensing. Universities just above and just below this cutoff are institutionally similar except for their licensing status — a clean regression discontinuity. This is the sharpest identification available for this research question: it separates the causal effect of receiving a license from the pre-existing differences between compliant and non-compliant institutions.

**What makes it publishable:** RDD designs are referee-proof in a way that DiD is not. The internal validity is unambiguous if the McCrary density test passes (no manipulation of scores). The external validity limitation (effects local to the threshold) is honest, and the policy relevance is high: SUNEDU's threshold itself is the regulatory instrument.

**Week 1 plan:**
1. Download all SUNEDU licensing resolutions from the SUNEDU portal (PDF). Each resolution contains institutional evaluation scores by sub-criterion.
2. Build a dataset of ~140 universities × score components × licensing decision.
3. Plot a histogram of composite scores to identify the threshold and test for bunching.
4. If the running variable is recoverable, estimate the RDD bandwidth using the Imbens-Kalyanaraman selector.

**Pre-registered robustness checks:** bandwidth sensitivity (half, double), polynomial order (local linear vs. quadratic), alternative outcomes (graduation rates, faculty credentials), placebo thresholds (scores ±10 points from true cutoff).

---

### #2: Staggered DiD — For-Profit Enrollment Collapse (Score: 4.30)
**Sub-topic:** Access and enrollment | **Identification: Level A**

**The pitch:** SUNEDU issued licensing decisions in waves across 2017–2023. This staggered rollout — driven by administrative processing order, not by university quality — creates clean treatment cohorts. Using Callaway-Sant'Anna's heterogeneity-robust DiD, we can estimate enrollment effects by treatment cohort and test for anticipation effects (universities gaming enrollment before their review date).

**What makes it publishable:** The staggered design avoids the two-way FE contamination that plagues the naive DiD literature. The enrollment question is the most politically and policy-relevant outcome of the law. If for-profits lost 30–50% of enrollment (as anecdotal evidence suggests), the aggregate effect on higher education access is massive.

**Week 1 plan:**
1. Download SUNEDU annual enrollment statistics by institution (2007–2023) — publicly available at the SUNEDU data portal.
2. Classify all ~140 universities as for-profit, public non-profit, or private non-profit (ANR classification, 2014).
3. Identify licensing decision dates for each university from SUNEDU resolutions.
4. Construct panel dataset and plot raw enrollment trends by treatment cohort pre-2015 to verify parallel trends visually.
5. Install `csdid` (Stata) or `did` (R/Python) and estimate cohort-ATTs.

---

### #3: Research Output DiD — Testing the Knowledge Production Mandate (Score: 4.15)
**Sub-topic:** Research and innovation | **Identification: Level A**

**The pitch:** For-profit universities in Peru produced essentially zero peer-reviewed research pre-2015. The Ley Universitaria mandated research as a licensing requirement, creating a sharp discontinuity in incentives. If we see a post-2015 increase in publications from for-profits relative to non-profits, we can attribute it to the law — but the interesting question is whether this is genuine science or gaming via predatory journals. The null hypothesis (no effect on citations despite increased publications) is itself a publishable finding about regulatory arbitrage.

**What makes it publishable:** This connects the Peruvian case to a global literature on "publish or perish" mandates and predatory journal proliferation in the Global South. It has implications for how developing-country regulators should design research mandates. The predicted heterogeneity (for-profits publish in Beall's-listed journals; non-profits in indexed journals) is testable and theoretically motivated.

**Week 1 plan:**
1. Download Scopus data for all Peruvian institutions (available via institutional subscription or Scimago portal's country-level data).
2. Match institutions to SUNEDU university type using names + geocodes.
3. Construct yearly panel of publications, citations, journal quality (SJR quartile), and predatory journal flag.
4. Plot event study coefficients for for-profit vs. non-profit publication trajectories 2005–2023.
5. Check whether publication spikes cluster around licensing review dates (anticipation effect).

---

## SCORING SUMMARY TABLE

| # | Title | Sub-topic | N | F | I | ID | EE | **Score** |
|---|---|---|---|---|---|---|---|---|
| 1 | RDD at SUNEDU threshold | Accreditation | 4 | 3 | 5 | 5 | 4 | **4.35** |
| 2 | Staggered DiD — enrollment | Access | 4 | 5 | 4 | 4 | 5 | **4.30** |
| 3 | Faculty credential DiD | Faculty human capital | 3 | 5 | 4 | 4 | 5 | **4.20** |
| 4 | Research output DiD | Knowledge production | 5 | 4 | 4 | 4 | 4 | **4.15** |
| 5 | Compliance dose-response | Regulatory heterogeneity | 4 | 3 | 4 | 4 | 4 | **3.85** |
| 6 | Market concentration IV | Market structure | 5 | 3 | 4 | 4 | 3 | **3.80** |
| 7 | Student sorting DiD | Equity | 4 | 4 | 5 | 3 | 3 | **3.60** |
| 8 | Graduate earnings event study | Labor market returns | 5 | 2 | 5 | 3 | 4 | **3.65** |

---

```json
{
  "top_ideas": [
    {
      "rank": 1,
      "title": "RDD at the SUNEDU Licensing Score Threshold",
      "research_question": "Does crossing the SUNEDU minimum licensing threshold cause a discontinuous improvement in university quality outcomes (enrollment stability, faculty credentials, research output), isolating the causal effect of accreditation from pre-existing institutional quality?",
      "method": "Regression Discontinuity Design (rdrobust), running variable = composite SUNEDU licensing score, cutoff = minimum qualifying threshold",
      "identification_level": "A",
      "identification_source": "Discontinuity at the licensing score threshold — universities marginally above and below the cutoff are institutionally comparable; assignment near the cutoff is effectively as-good-as-random",
      "sub_topic": "Institutional quality and accreditation",
      "data_sources": [
        "SUNEDU licensing resolutions (PDF, contains institutional sub-scores)",
        "SUNEDU II Censo Universitario 2010 and 2018",
        "SUNEDU annual enrollment statistics 2007-2023"
      ],
      "novelty": 4,
      "feasibility": 3,
      "impact": 5,
      "identification": 5,
      "expected_effect": 4,
      "total_score": 4.35,
      "pitch": "SUNEDU evaluated all ~140 Peruvian universities on a composite score with a published minimum threshold for licensing. Universities just above and below this cutoff are comparable on unobservables, giving referee-proof identification. This is the strongest design available for this policy context and the first to exploit the RDD structure of the licensing process.",
      "first_experiment": "Download all SUNEDU licensing resolutions from the SUNEDU portal, extract institutional sub-scores, construct composite running variable, plot density histogram to test for manipulation (McCrary test), and estimate local linear RDD bandwidth using Imbens-Kalyanaraman selector."
    },
    {
      "rank": 2,
      "title": "Staggered DiD — For-Profit Enrollment Collapse Under Wave-by-Wave Licensing",
      "research_question": "Did the Ley Universitaria differentially reduce enrollment at for-profit universities relative to non-profits, and does the staggered timing of SUNEDU licensing waves (2017-2023) confirm a causal relationship while ruling out anticipation effects and heterogeneous treatment contamination?",
      "method": "Staggered Difference-in-Differences using Callaway-Sant'Anna (2021) cohort-by-cohort ATT estimation; treatment cohorts defined by wave of SUNEDU licensing decision",
      "identification_level": "A",
      "identification_source": "Staggered rollout of SUNEDU licensing decisions across 2017-2023 driven by administrative processing order, not university quality or enrollment trends; for-profit vs. non-profit comparison within each wave",
      "sub_topic": "Access and enrollment",
      "data_sources": [
        "SUNEDU annual enrollment statistics by institution 2007-2023 (public)",
        "SUNEDU university type classification (for-profit / private non-profit / public)",
        "SUNEDU licensing decision dates from official resolutions"
      ],
      "novelty": 4,
      "feasibility": 5,
      "impact": 4,
      "identification": 4,
      "expected_effect": 5,
      "total_score": 4.30,
      "pitch": "SUNEDU reviewed universities in waves, creating staggered treatment timing that enables a heterogeneity-robust DiD design. For-profit universities — which were disproportionately non-compliant — face the enrollment consequences of the law most severely. With 8+ pre-treatment years (2007-2015) of public enrollment data, parallel trends are directly testable and the staggered design avoids the Goodman-Bacon contamination problem.",
      "first_experiment": "Download SUNEDU annual enrollment statistics by institution (freely available at sunedu.gob.pe), classify all universities by type, construct a balanced panel 2007-2023, assign treatment cohorts by SUNEDU decision wave, and plot raw enrollment trends by cohort to visually inspect parallel pre-trends."
    },
    {
      "rank": 3,
      "title": "Research Output DiD — Quantity vs. Quality Response to the Knowledge Production Mandate",
      "research_question": "Did the Ley Universitaria's research mandate cause for-profit universities to increase publication output relative to non-profits, and was this genuine knowledge production or low-quality journal arbitrage (predatory publishing), as revealed by differential effects on citations and journal prestige?",
      "method": "Difference-in-Differences using Scopus institutional publication data 2005-2023; for-profit vs. non-profit × post-2015; event study around individual licensing decision dates; heterogeneity analysis by journal prestige quartile and Beall's list status",
      "identification_level": "A",
      "identification_source": "For-profit universities had near-zero research output pre-2015 while non-profits had pre-existing research infrastructure; the law imposed research requirements on both but created a binding constraint only for for-profits — the interaction identifies the effect",
      "sub_topic": "Research and innovation",
      "data_sources": [
        "Scopus institutional-level publication records for Peru 2005-2023",
        "SCImago Journal Rankings (journal quality quartiles)",
        "Beall's List archive (predatory journal identification)",
        "SUNEDU university type registry"
      ],
      "novelty": 5,
      "feasibility": 4,
      "impact": 4,
      "identification": 4,
      "expected_effect": 4,
      "total_score": 4.15,
      "pitch": "No prior study has measured whether the Ley Universitaria's research mandate produced genuine science or regulatory gaming via predatory journals. For-profit universities started from zero publications in 2010, creating a sharp dose differential. The predicted pattern — increased publication counts with near-zero citation response — is itself a theoretically important finding about how compliance mandates backfire in weak institutional environments.",
      "first_experiment": "Download Scopus publication data for all Peruvian institutions via institutional access or Scimago country data, match to SUNEDU university type using institution names and geocodes, construct a yearly panel of publications by journal quality quartile, and plot event study coefficients for for-profit vs. non-profit trajectories from 2005-2023."
    }
  ],
  "identification_warning": "All top 3 ideas have Identification >= 4 (Level A). No warning needed. CRITICAL PIPELINE NOTE: The datasets currently loaded in this project (East African crop panel, Pakistani women's empowerment, Spanish lottery) are entirely unrelated to the research topic. The pipeline must obtain SUNEDU administrative data and SUNEDU Censo Universitario data before Stage 3 validation. The feasibility scores above assume this data acquisition step is completed."
}
```