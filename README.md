# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## 1. Business Context

A subscription-based digital product company has launched a new onboarding and
activation campaign. The goal of the campaign is to improve user conversion and
early engagement. Users were randomly split into two groups:

- **Control group:** the existing onboarding experience
- **Treatment group:** the new campaign experience

Leadership needs to decide whether the new experience should be rolled out to all
users. This repository frames the business problem, defines success metrics,
analyzes the experiment results, evaluates guardrail metrics, and makes a final
data-supported recommendation.

---

## 2. Business Problem Statement (Task 1)

### What decision needs to be made
The company must decide what to do with the new onboarding and activation
campaign (the Treatment experience). The possible outcomes are:
- **Launch** the new experience to all users,
- **Do not launch** and keep the existing experience,
- **Launch only for a selected segment** (e.g., a specific region, device, or
  traffic source where it clearly wins), or
- **Continue testing** if the evidence is not yet conclusive.

This is fundamentally a *go / no-go* product decision that should be driven by
evidence from the A/B experiment rather than opinion.

### Who the decision impacts
- **New and prospective users**, whose first experience of the product
  (onboarding, trial, and activation) is directly shaped by which version wins.
- **The growth / product team**, who own the campaign and are accountable for
  conversion and activation outcomes.
- **The support team**, who absorb the workload if the new flow confuses users
  and generates more tickets.
- **The finance / leadership team**, because conversion and refund behavior
  feed directly into recurring revenue and margin.

### What metric should improve
The primary metric the campaign is intended to improve is the **paid conversion
rate** — the share of users who become paying customers. For a subscription
business this is the point where activation turns into recurring revenue, so it
is the clearest signal that the new experience is creating real business value.
Supporting funnel metrics (landing-page visit rate, trial start rate, onboarding
completion rate) and value metrics (average revenue per user, average revenue
per converted user) are tracked to explain *why* conversion moves.

### What risks must be monitored (guardrails)
A higher conversion rate is not automatically a good outcome. The following
risks must be monitored so we do not ship a change that wins on conversion while
quietly damaging the business:
- **Refund rate** — are newly converted users immediately asking for refunds?
- **Support ticket rate** — is the new flow confusing users and increasing
  support load?
- **Revenue quality** — is average revenue per converted user holding up, or are
  we attracting low-value payers?
- **Engagement score** — are converted users actually engaging, or churning early?
- **Segment-level decline** — is the Treatment helping overall but hurting a
  specific region, device, or traffic source?

### What evidence is required before making a recommendation
Before recommending a launch we require:
1. A **clean, validated dataset** (missing values, duplicate user IDs, invalid
   binary values, and revenue outliers checked and documented).
2. A **side-by-side summary** of Control vs Treatment across the full funnel,
   revenue, and guardrail metrics, including a breakdown by segment.
3. A **statistical hypothesis test** on the North Star metric (paid conversion
   rate) showing whether the observed difference is statistically significant at
   a stated significance level, not just random noise.
4. A **guardrail review** confirming that no critical guardrail metric degrades
   in a way that would offset the conversion gain.

Only if the conversion improvement is statistically meaningful **and** the
guardrails stay healthy should a full launch be recommended.

---

## 3. Dataset Description

The dataset (`data/campaign_experiment_data.xlsx`) contains 1,408 raw user records
(1,400 after de-duplication) from the onboarding/activation A/B experiment. Each
row is one user with the following fields: `user_id`, `signup_date`,
`experiment_group` (Control/Treatment), segment attributes (`region`,
`device_type`, `traffic_source`, `plan_type`), funnel flags
(`visited_landing_page`, `started_trial`, `completed_onboarding`,
`converted_to_paid`), and outcome metrics (`revenue_30d`, `support_tickets_30d`,
`refund_requested`, `days_to_convert`, `engagement_score`). Funnel and refund
fields are binary (0/1); `days_to_convert` is populated only for users who
converted. Groups: Control = 690, Treatment = 710 (after cleaning).

## 4. North Star Metric Selected (Task 2)

**North Star Metric: Paid Conversion Rate** = users converted to paid / total users.

**Why it is the main success metric.** The campaign exists to turn new signups
into paying subscribers, and paid conversion rate is the single point in the
funnel where activation becomes actual business value. It sits at the end of the
funnel, so it absorbs the effect of every upstream step (landing page → trial →
onboarding) into one outcome leadership can act on. It is also the true
bottleneck in this dataset — only 72 of 1,408 users converted — so it has the
most room to improve and the highest business leverage.

**Why the other metrics are supporting, not the North Star.** Landing-page visit
rate, trial start rate, and onboarding completion rate are earlier funnel steps:
necessary but not sufficient, since a user can complete them all and still never
pay. They are best used as diagnostic metrics that explain *why* conversion
moves. Average revenue per user and revenue per converted user measure money
directly, but the revenue data is heavily skewed (median 0, max 8,610), so a few
high spenders can distort them — making them better as *quality* checks than as
the headline number.

**How it connects to business growth.** Each paid conversion starts a recurring
revenue stream that compounds month over month as users keep paying. More payers
→ more recurring revenue → more budget for acquisition and product investment,
creating a growth loop. Because conversion is the funnel's narrowest point,
improving it has a larger downstream effect on total revenue than improving any
single upstream step.

**What could go wrong if optimized blindly.** Conversion can be pushed up with
aggressive or misleading tactics that attract low-quality payers who convert and
then immediately request refunds, raise support tickets, or churn after one
payment. The headline conversion rate would rise while revenue quality, customer
experience, and retention quietly deteriorate. This is why paid conversion rate
is paired with guardrail metrics (refund rate, support ticket rate, revenue per
converted user, engagement score) so a conversion "win" is only accepted if it
does not damage the business underneath.

## 5. KPI Tree Summary (Task 3)

The North Star metric (**Paid Conversion Rate**) breaks down into three primary
drivers, each with two sub-drivers, plus three guardrail metrics. See
`outputs/kpi_tree.png`.

- **Acquisition & Reach** → Landing Page Visit Rate, Traffic Source Mix
- **Trial Activation** → Trial Start Rate, Onboarding Completion Rate
- **Monetization Quality** → Avg Revenue per User, Avg Revenue per Converted User
- **Guardrails (must not degrade):** Refund Rate, Support Ticket Rate, Engagement Score

Logic: a paid conversion only happens if users are reached and visit (Acquisition),
then activate by starting a trial and completing onboarding (Trial Activation),
and the resulting revenue is healthy rather than low-quality (Monetization
Quality). The guardrails ensure a conversion gain is not achieved at the cost of
refunds, support load, or disengaged users.

KPI tree image: `outputs/kpi_tree.png` (preview: `screenshots/kpi_tree_preview.png`).

## 6. Experiment Analysis Approach & Data Quality Handling (Task 4)

The raw dataset (`data/campaign_experiment_data.xlsx`, 1,408 rows) was cleaned and
saved to `analysis/experiment_analysis.xlsx`, which contains three sheets:
`cleaned_data`, `data_quality_checks`, and `segment_distribution`. The raw file is
preserved untouched; all cleaning happens in the analysis workbook.

**Group counts.** Treatment = 715, Control = 693 (raw). After de-duplication the
groups remain well balanced, so the experiment is not skewed toward one arm.

**Duplicate user IDs.** 8 duplicate `user_id` rows were found and removed, keeping
the first occurrence (1,408 → 1,400 rows). A user should appear only once.

**Missing values — handled by type, not blanket deletion:**
- `device_type` (18) and `traffic_source` (24): filled with `"Unknown"` so the
  rest of each user's valid funnel data is retained.
- `engagement_score` (14): left blank and excluded from averages — imputing a fake
  score would distort a guardrail metric.
- `days_to_convert` (1,336 blank): **not a defect.** It is only populated for the
  72 users who converted; the blanks correspond exactly to non-converters and are
  left as-is.

**Invalid binary values.** All five binary columns (`visited_landing_page`,
`started_trial`, `completed_onboarding`, `converted_to_paid`, `refund_requested`)
contain only 0/1 — no invalid values found.

**Outliers in revenue.** Revenue is heavily right-skewed (median 0, max ≈ 8,610)
because ~95% of users never converted and have £0 revenue, so a standard IQR test
flags every paying user as an "outlier." These are legitimate revenue values from
real converters, **not errors**, so they were **kept, not deleted**. The top 1%
of revenues (14 rows) are marked in a `revenue_outlier_flag` column so they can be
reviewed during revenue-quality analysis without removing the signal we care about.

**Segment distribution across groups.** Region, device type, traffic source, and
plan type were cross-tabulated against group (see `segment_distribution` sheet) to
confirm segments are spread across both Control and Treatment, so segment-level
comparisons later are valid.

**Experiment summary (Task 5).** `outputs/experiment_summary.xlsx` compares
Control vs Treatment across all 11 required metrics (user count, the four funnel
rates, two revenue metrics, refund rate, support ticket rate, engagement score,
and days to convert). Three of these are additionally broken down by segment —
conversion rate by region, by device type, and by traffic source. Headline
result: Treatment beats Control across the entire funnel and converts users
faster, but shows lower revenue per converted user and a higher support ticket
rate (guardrail concerns), and underperforms Control in the Social traffic
segment.

**Data integrity note.** Funnel logic was checked and is internally consistent —
no user converted without a trial, and no trial occurred without a landing-page
visit.

## 7. Hypothesis Test Summary (Tasks 6 & 7)

**Metric tested:** Paid conversion rate (North Star).
**H0:** no difference in conversion rate between Control and Treatment
(p_treatment = p_control). **H1:** Treatment converts higher (p_treatment >
p_control). **Test:** one-tailed two-proportion z-test at alpha = 0.05.

**Inputs:** Control 22/690 = 3.19%; Treatment 50/710 = 7.04%; pooled = 5.14%;
SE = 0.0118.
**Result:** Z = 3.26, one-tailed p-value = 0.0005.
**Decision:** p = 0.0005 < 0.05 -> **reject H0** — the conversion lift is
statistically significant and not due to chance.

Full setup and interpretation are in `analysis/hypothesis_test_notes.md`; the
Excel calculation is captured in `screenshots/hypothesis_test_output.png`. Note
that this test confirms the conversion gain is real but does not by itself justify
a launch — the guardrail review (Section 8) determines whether the gain is worth
the risks.

## 8. Guardrail Metrics Considered (Task 8)

A statistically significant conversion lift is not sufficient on its own. Five
guardrails were evaluated to check whether the Treatment damages the business
underneath the headline gain.

| Guardrail | Control | Treatment | Direction | Risk |
|---|---|---|---|---|
| Support ticket rate | 14.78% | 24.79% | Worse (+10 pts) | **High** |
| Avg revenue per converted user | 1,630.10 | 770.41 | Worse (-53%) | **High** |
| Refund rate | 0.00% | 0.42% | Slightly worse | Low |
| Engagement score | 57.03 | 62.94 | Better | None |
| Days to convert | 8.86 | 6.40 | Better (faster) | None |
| Social traffic conversion | 7.75% | 6.06% | Worse in segment | Medium |

**Two guardrails raise real concern:**
- **Support ticket rate** jumps from 14.8% to 24.8% — Treatment users contact
  support far more often, suggesting the new flow may confuse users or create
  friction. This adds operational cost and signals a worse experience.
- **Revenue per converted user** falls by more than half (1,630 → 770). Treatment
  converts more users but each is worth less, so it attracts a higher volume of
  lower-value customers. (Caveat: Control's figure rests on only 22 converters,
  so it is a fragile, high-variance number.)

**Two guardrails are positive:** engagement is higher (62.94 vs 57.03) and users
convert faster (6.4 vs 8.9 days) — both support the Treatment.

**One segment risk:** Social is the only segment where Control beats Treatment on
conversion (7.75% vs 6.06%), so the new experience may not suit social-sourced
users.

## 9. Final Recommendation (Task 9)

**Recommendation: Launch — but in a staged/conditional way, not a blind full
rollout.**

The conversion lift is real and large (3.19% → 7.04%, p = 0.0005), consistent
across every region and device, with better engagement and faster conversion.
That is a strong case to launch. However, the higher support ticket rate and the
sharp drop in revenue per converted user mean a blind 100% launch carries real
risk. The balanced recommendation is to **roll the Treatment out broadly while
(a) excluding or separately testing the Social segment, (b) investing in support
content / onboarding fixes to bring the ticket rate down, and (c) monitoring
revenue per converted user to confirm the lower-value-customer effect is not
permanent.** If the company wants a single verdict, it is **Launch**, because the
North Star improves significantly and most guardrails are healthy — but launch
with the named conditions and monitoring in place.

## 10. Assumptions and Limitations

- **Small converter base.** Only 72 users converted (22 Control, 50 Treatment).
  Conversion-based metrics — especially Control's revenue per converted user — are
  built on small samples and are sensitive to a few individuals.
- **Revenue skew.** Revenue is heavily right-skewed; a few high spenders strongly
  influence revenue averages, so revenue-quality conclusions are directional.
- **Missing values.** 18 device_type, 24 traffic_source (filled "Unknown") and 14
  engagement_score (left blank) values were missing; these were handled but
  represent minor uncertainty.
- **Short window.** Metrics are 30-day; long-term retention, churn, and lifetime
  value are not observed and could change the revenue-quality picture.
- **Correlation, not mechanism.** The data shows the Treatment is associated with
  higher conversion and higher support load, but does not explain *why*.

## 11. Screenshots Included

- `screenshots/summary_metrics.png` — Control vs Treatment summary table
- `screenshots/hypothesis_test_output.png` — two-proportion z-test output
- `screenshots/kpi_tree_preview.png` — KPI tree image
