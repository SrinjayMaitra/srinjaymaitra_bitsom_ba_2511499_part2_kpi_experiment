# Hypothesis Test Notes

## Metric Being Tested
**Paid Conversion Rate** = users converted to paid / total users in the group.

This is the experiment's North Star metric. The onboarding campaign exists to
turn more users into paying subscribers, so paid conversion rate is the metric
that most directly answers the business question "should we launch the new
experience?" Funnel metrics (landing, trial, onboarding) and revenue metrics are
supporting/quality measures, but the launch decision hinges on conversion, so
that is the metric we formally test.

## Reason for Choosing This Metric
- It is the North Star and the metric leadership cares about for the go/no-go
  decision.
- It sits at the end of the funnel and captures the campaign's ultimate goal
  (paying customers), rather than an intermediate step.
- Observed values: Control = 3.19% (22 of 690), Treatment = 7.04% (50 of 710).
  We need to know whether this gap is real or could be explained by chance.

## Hypotheses

- **Null hypothesis (H0):** There is no difference in paid conversion rate
  between the Control and Treatment groups. Any observed difference is due to
  random chance.
  Formally: p_treatment = p_control (or p_treatment - p_control = 0).

- **Alternate hypothesis (H1):** The Treatment group has a *higher* paid
  conversion rate than the Control group.
  Formally: p_treatment > p_control.

## One-Tailed vs Two-Tailed
**One-tailed (right-tailed).**

We are not asking the neutral question "is Treatment different from Control?"
We are asking the directional business question "is Treatment *better* than
Control?" The company will only launch the new experience if it *improves*
conversion, so we test specifically for an increase. This places the entire
rejection region in the upper tail.

## Significance Level
**alpha = 0.05 (5%).**

This is the standard threshold for business A/B testing. It means we accept a 5%
risk of concluding the Treatment is better when it actually is not (a false
positive / Type I error).

## Test Used
**Two-proportion z-test.**

The metric is a proportion (converted vs not converted) compared across two
independent groups (Control and Treatment), so the two-proportion z-test is the
appropriate test. It uses a pooled conversion proportion to compute the standard
error, produces a z-statistic, and converts that to a one-tailed p-value.

## Decision Rule
- If **p-value < 0.05** -> reject H0. The improvement in conversion is
  statistically significant; the lift is unlikely to be due to chance.
- If **p-value >= 0.05** -> fail to reject H0. The observed lift could be
  explained by random variation, so it is not yet conclusive evidence.

## Interpretation Logic (connected to the business decision)
- Rejecting H0 supports (but does not by itself complete) the case for launching
  the Treatment, because it confirms the conversion gain is real.
- However, a statistically significant conversion lift is **not sufficient** on
  its own. The final recommendation must also pass the guardrail review
  (refund rate, support ticket rate, revenue per converted user, engagement,
  and segment-level performance). A significant lift with damaged guardrails may
  still argue against a full launch.
- This test answers only one question: "is the conversion improvement real?"
  The guardrail analysis (Task 8) answers "is it worth it?"

## Test Result

**Test inputs:**
- Control: 22 conversions out of 690 users -> p1 = 3.19%
- Treatment: 50 conversions out of 710 users -> p2 = 7.04%
- Pooled proportion (p) = (22 + 50) / (690 + 710) = 5.14%
- Standard error (SE) = 0.0118

**Test output:**
- Z-statistic = 3.26
- P-value (one-tailed) = 0.0005

**Decision rule applied:** p-value 0.0005 < alpha 0.05 -> **Reject H0.**

**Business interpretation:**
The Treatment group's paid conversion rate (7.04%) is more than double the
Control group's (3.19%), and the two-proportion z-test shows this difference is
highly statistically significant (p = 0.0005). There is only about a 0.05% chance
of observing a gap this large if the two experiences truly converted at the same
rate, so the improvement is real and not due to random chance.

This is strong evidence **in favor** of the Treatment on the North Star metric.
However, statistical significance on conversion alone does not justify a launch.
The decision must still pass the guardrail review (Task 8): Treatment shows a
higher support ticket rate (24.8% vs 14.8%), lower average revenue per converted
user (770 vs 1,630), and underperforms Control specifically in the Social traffic
segment. The z-test confirms the conversion gain is genuine; the guardrail
analysis determines whether that gain is worth the associated risks.

**Cross-check:** A two-sample t-test on the same conversion data produces a
matching result (t ≈ 3.28, one-tailed p ≈ 0.0005), confirming the z-test
conclusion. Both tests agree the conversion lift is statistically significant.

**Test evidence:** see `screenshots/hypothesis_test_output.png`.
