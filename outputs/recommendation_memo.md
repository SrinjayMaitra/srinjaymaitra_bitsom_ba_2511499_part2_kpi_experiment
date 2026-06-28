# Recommendation Memo

## Business Problem (Summary)

**Decision to be made:** Whether to launch the new onboarding and activation
campaign (Treatment) to all users, keep the existing experience (Control),
launch only for a selected segment, or continue testing.

**Who it impacts:** New users (their first product experience), the growth/product
team (who own conversion and activation), the support team (who absorb extra
load if the flow confuses users), and finance/leadership (recurring revenue and
margin).

**Metric that should improve:** Paid conversion rate — the share of users who
become paying customers — supported by funnel metrics (landing-page visit,
trial start, onboarding completion) and value metrics (revenue per user, revenue
per converted user).

**Risks to monitor (guardrails):** Refund rate, support ticket rate, revenue
quality (revenue per converted user), engagement score, and segment-level
decline. A conversion gain must not come at the cost of these.

**Evidence required before recommending:** (1) a cleaned and validated dataset,
(2) a Control vs Treatment summary across funnel, revenue, and guardrails
including by segment, (3) a statistical hypothesis test on paid conversion rate,
and (4) a guardrail review confirming no critical metric degrades. A full launch
is justified only if the conversion lift is statistically significant **and**
guardrails remain healthy.

---

## North Star Metric

**Paid Conversion Rate** (users converted to paid / total users) is the North
Star. It is the point where activation becomes recurring revenue, it absorbs the
whole upstream funnel into one actionable outcome, and it is the funnel's true
bottleneck (only 72 of 1,408 users converted). Funnel metrics (landing-page
visit, trial start, onboarding completion) are supporting diagnostics, and
revenue metrics are quality checks distorted by a few high spenders. If optimized
blindly, conversion can be inflated by attracting low-quality payers who refund
or churn, which is why it is evaluated alongside guardrail metrics.

---

## Executive Summary

The new onboarding and activation experience (Treatment) was tested against the
existing experience (Control) across 1,400 users. Treatment **more than doubled
paid conversion** (3.19% → 7.04%), a statistically significant result
(two-proportion z-test, Z = 3.26, p = 0.0005), and the lift held across every
region and device. Engagement rose and users converted faster. However, Treatment
also **doubled the support ticket rate** (14.8% → 24.8%) and **halved revenue per
converted user** (1,630 → 770), and it underperformed Control in the Social
traffic segment. The recommendation is to **launch with conditions** — broad
rollout paired with support-experience fixes, separate handling of the Social
segment, and active monitoring of revenue quality.

## KPI Tree Explanation

The North Star (Paid Conversion Rate) decomposes into three primary drivers, each
with two sub-drivers, plus three guardrails (see `outputs/kpi_tree.png`):
- **Acquisition & Reach** → landing page visit rate, traffic source mix
- **Trial Activation** → trial start rate, onboarding completion rate
- **Monetization Quality** → avg revenue per user, avg revenue per converted user
- **Guardrails** → refund rate, support ticket rate, engagement score

A conversion only occurs if users are reached, activate through trial and
onboarding, and produce healthy revenue — while guardrails ensure the gain is not
bought at the cost of refunds, support load, or disengagement.

## Experiment Result Summary

| Metric | Control | Treatment |
|---|---|---|
| Paid conversion rate | 3.19% | 7.04% |
| Landing page visit rate | 63.62% | 72.39% |
| Trial start rate | 25.07% | 29.01% |
| Onboarding completion rate | 15.65% | 21.13% |
| Avg revenue per user | 51.97 | 54.25 |
| Avg revenue per converted user | 1,630.10 | 770.41 |
| Refund rate | 0.00% | 0.42% |
| Support ticket rate | 14.78% | 24.79% |
| Avg engagement score | 57.03 | 62.94 |
| Avg days to convert | 8.86 | 6.40 |

Treatment wins across the entire funnel and improves engagement and speed to
convert.

## Hypothesis Test Interpretation

A one-tailed two-proportion z-test on paid conversion rate (H0: no difference;
H1: Treatment higher; α = 0.05) returned Z = 3.26 and p = 0.0005. Since
p < 0.05 we **reject H0**: the conversion improvement is real and highly unlikely
to be due to chance. A two-sample t-test on the same data gives a matching result
(t ≈ 3.28, p ≈ 0.0005), confirming the finding.

## Guardrail Analysis

- **Support ticket rate (14.8% → 24.8%): high risk.** The new flow may confuse
  users, adding support cost and signaling friction.
- **Revenue per converted user (1,630 → 770): high risk.** Treatment brings more
  but lower-value customers. (Control's figure rests on only 22 converters, so it
  is high-variance.)
- **Refund rate (0.0% → 0.42%): low risk.** Slightly higher but small.
- **Engagement (57.0 → 62.9) and days to convert (8.9 → 6.4): positive.** Both
  favor Treatment.

## Segment-Level Insight

The conversion lift is consistent across all regions and all devices — the
biggest gains are on Mobile (2.6% → 7.4%) and Tablet (1.8% → 7.1%), the largest
user base. The single exception is the **Social traffic segment**, where Control
(7.75%) beats Treatment (6.06%) — the only place the new experience loses.

## Final Recommendation

**Launch — with conditions (staged rollout), not a blind 100% launch.**

The North Star improves significantly and consistently, and most guardrails are
healthy or positive, which justifies launching. But the higher support load and
lower revenue per converted user mean the rollout should be paired with:
1. excluding or separately re-testing the **Social** segment,
2. **support/onboarding improvements** to reduce the ticket-rate spike, and
3. **monitoring revenue per converted user** to confirm the lower-value effect is
   temporary, not structural.

If a single binary verdict is required, it is **Launch**, conditioned on the above
monitoring and fixes.

## Risks and Limitations

- Only 72 converters total; conversion-revenue metrics rest on small samples.
- Revenue is heavily skewed; a few large spenders drive revenue averages.
- 30-day window only — long-term retention, churn, and lifetime value unknown.
- Some missing demographic/engagement values were imputed or excluded.
- The data shows associations, not the underlying cause of higher support load.

## Next Steps

1. Roll out Treatment to all non-Social segments.
2. Run a focused follow-up test for the Social segment.
3. Ship support-experience and onboarding-clarity fixes; re-measure ticket rate.
4. Track revenue per converted user and refund rate weekly for 60–90 days.
5. Extend measurement to retention and lifetime value before declaring success.
