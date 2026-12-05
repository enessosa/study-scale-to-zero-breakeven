# Study 02 – Break-even of Scale-to-Zero

> **Status:** ⚪ Draft – hypotheses are preliminary and **not yet pre-registered**. The full study design follows after Study 01, Phase 1.

## Goal

At what usage profile does an always-on deployment become cheaper than scale-to-zero, and what does scale-to-zero cost in terms of user experience?

**Viewpoint:** cloud / solution architect deciding on the operating model of business applications.

## Draft Hypotheses

| ID | Hypothesis |
|----|------------|
| H1 | A break-even point exists between 10,000 and 500,000 requests per day. |
| H2 | For the same daily volume, an office-hours traffic profile has a break-even point at least 3× higher than evenly distributed traffic. |
| H3 | Below the break-even point, at least 5 % of requests hit a cold start (JVM variant). |
| H4 | Native compilation shifts the break-even point upwards by at least 2×. |

## Planned Method

1. Measure unit parameters: cost per active second, cold start duration, scale-in cooldown
2. Build a cost model that produces a cost curve per traffic profile
3. Validate the model with 3–4 real 24-hour runs on Azure Container Apps

## Architecture Translation

A decision matrix that classifies applications by usage profile: scale-to-zero, always-on, or native + scale-to-zero.

## Related

- System under test: [`shop-reference-app`](../shop-reference-app)
- Builds on: Study 01 – Java Native Compilation on Serverless Containers
