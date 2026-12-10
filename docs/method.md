# Method (Draft)

## Planned Method

1. Measure unit parameters: cost per active second, cold start duration, scale-in cooldown
2. Build a cost model that produces a cost curve per traffic profile
3. Validate the model with 3–4 real 24-hour runs on Azure Container Apps

## Architecture Translation

A decision matrix that classifies applications by usage profile: scale-to-zero, always-on, or native + scale-to-zero.
