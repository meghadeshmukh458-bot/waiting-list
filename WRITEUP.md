# Waiting List: sponsor the pets likely to wait longest

## Problem
Pets that stay unadopted keep costing shelters and rescuers food and vet care. Donors rarely know which pets these are.

## Solution
A web add-on that estimates each pet's chance of waiting 100+ days, shows those pets first, and splits one gift across the top three in proportion to risk. Each pet has a care goal cap (RM 150 in the demo), so money does not pile up on one animal.

## Who pays, and how money arrives
Pet lovers give one-off gifts. In production a payment gateway would collect them and pay the verified rescuer or shelter monthly. **In this prototype payments and payouts are simulated.** No live PetFinder.my data is used.

## Data and method
PetFinder.my Adoption Prediction starter data, 14,993 profiles. Target: AdoptionSpeed = 4 (not adopted after 100 days). Gradient boosting on 16 listing fields; the trees are exported as JSON and scored in the browser. Logistic regression is the comparison.

## Validation
5-fold GroupKFold by RescuerID, so one rescuer never appears in both train and test.

- rows 14993; base rate 0.28; baseline Brier 0.202
- logistic; AUC 0.658; Brier 0.19; long-wait rate in top 20% 0.456
- gradient boosting; AUC 0.746; Brier 0.17; long-wait rate in top 20% 0.571

## Cost and funds per 1,000 monthly active users (assumptions, not measured)
- Hosting and inference: static page, browser scoring; expected RM 0 on a free tier (check the provider's limits).
- Funds: 1% give RM 20 = RM 200 a month. At 0.5% it is RM 100; at 2%, RM 400.
- Gateway fees (assume about 5% on small gifts) = about RM 10 of RM 200. Verification staff time is not yet costed.

## Limitations
The model is modest: many high-scored pets will still be adopted sooner, and many long-wait pets will be missed. Photos and sentiment data are not used yet. Historical data may not reflect current adoption patterns. The score is a correlation, not a cause. A long-wait score says nothing about medical need. Rescuer verification, refunds and updates to donors are still to be built. A pilot is needed to test giving rates.
