---
description: Current supply, liquidity, rewards, fees, redemption, and exit rules in the December 2026 public model.
---

# Appendix · OPC token mechanics

This appendix describes the public market model as of December 10, 2026. Membership, task credits, and service usage are accounted for in the product. The market model records on-chain assets separately. A contract's execution can be checked against the relevant chain, deployment, and block. [OPC Market and Mechanisms, English edition](https://docs.google.com/presentation/d/19sdHEcaLFji-_1x3-bqHkw_PN0l7SqjGi3XHkViOnTM/edit)

## Supply and initial liquidity

**Total supply is 1.31 billion OPC (1,310,000,000 tokens).**

| Allocation | OPC tokens | Share of supply |
| --- | ---: | ---: |
| Mining pool for rewards and other designated uses | 1,000,000,000 | 76.34% |
| Initial OPC/SIGN pool | 300,000,000 | 22.90% |
| Airdrop cap | 10,000,000 | 0.76% |
| **Total** | **1,310,000,000** | **100%** |

![OPC supply allocation: 1 billion to the mining pool, 300 million to initial liquidity, and 10 million to the airdrop cap](../.gitbook/assets/opc-2026/en/token-distribution.png)

SIGN worth 500,000 USDT is paired with 300 million OPC. The model's initial reference price is approximately **0.001667 USDT per OPC**, calculated as 500,000 USDT divided by 300 million OPC. The initial liquidity position goes into the mining pool. [English market deck, slides 4–5](https://docs.google.com/presentation/d/19sdHEcaLFji-_1x3-bqHkw_PN0l7SqjGi3XHkViOnTM/edit)

## Deposit allocation and buybacks

After linking a referral, the public model specifies a minimum deposit of **1 USDT** per transaction. Allocation is based on SIGN actually received in the exchange. For every 100 SIGN received, 10 go to the market management pool, 20 are added to liquidity that day, and 70 are added in equal portions over ten days starting on the next UTC calendar day. Each addition uses half to buy OPC and half to pair with the purchased OPC. [English market deck, slides 6–8](https://docs.google.com/presentation/d/19sdHEcaLFji-_1x3-bqHkw_PN0l7SqjGi3XHkViOnTM/edit)

![For every 100 SIGN received, 10 go to market management, 20 are added to liquidity that day, and 70 over ten days](../.gitbook/assets/opc-2026/en/sign-allocation.png)

Under the published model, **0.1%** of the liquidity position held by the mining pool is withdrawn daily. The OPC returns to the mining pool. The SIGN is used to buy OPC, which also returns to that pool. If the OPC price declines **5%** from the reference price, a buyback uses **5%–10% of the market management pool's remaining balance**. The specific price reference, amount within the range, and execution frequency require verification against the relevant deployment.

## Rewards and claims

Static rewards are settled by UTC calendar day. The principal multiplied by the daily rate is converted into a quantity of OPC at the settlement price. The initial daily rate in the public model is **1%**, within a **0.5%–1%** range. A 24-hour price increase of at least 20% multiplies the following day's rate by 0.8. A decrease of at least 20% multiplies it by 1.2. The result stays within the published range.

Dynamic rewards have a separate budget equal to **50%** of the corresponding static reward. The allocation is **10%** for eligible direct referrals, **20%** for generation bonuses, up to **60%** for rank differentials, and **10%** for the same-rank bonus. Undistributed amounts remain in the mining pool. Airdrops are separate. An address with a linked referral and cumulative deposits of **100 USDT** can activate a one-time allocation worth **15 USDT**, unlocking up to **2 USDT worth of OPC** per day, subject to its remaining allocation and the overall cap. [English market deck, slides 9–17 and 23](https://docs.google.com/presentation/d/19sdHEcaLFji-_1x3-bqHkw_PN0l7SqjGi3XHkViOnTM/edit)

Team rank differentials use ranks immediately before settlement. The rates for V1 through V8 are 10%, 20%, 30%, 40%, 45%, 50%, 55% and 60% of the dynamic budget, respectively.

Moving up the referral chain, find the first two consecutive eligible sponsors who share a rank of V4 or higher. The higher of the two receives 10% of the dynamic budget as the same-rank bonus.

Suppose D (V1) generates a dynamic budget of 50 OPC and all sponsors qualify. C (V2) directly referred D and receives 10 OPC (50 × 20%) plus a direct referral reward of 5 OPC, for a total of 15 OPC. B (V3) receives 5 OPC (50 × (30% − 20%)) and A (V4) receives 5 OPC (50 × (40% − 30%)) in rank differentials.

| Claim option for static and dynamic rewards | Fee paid separately in equivalent SIGN | Release |
| --- | ---: | --- |
| Immediate | 20% | Full amount at once |
| 10 days | 15% | 1/10 every 24 hours |
| 20 days | 10% | 1/20 every 24 hours |

These are the options for new claims under the December 6 update.

## Sell tax, profit tax, and fee allocation

| Price decline at sale versus 24 hours earlier | Sell tax rate |
| --- | ---: |
| Below 15%, including a flat or rising price | 5% |
| At least 15% and below 20% | 20% |
| At least 20% and below 25% | 30% |
| At least 25% and below 30% | 40% |
| At least 30% | 49% |

The sell tax applies to the amount sold. A **20%** profit tax then applies to positive gains above the position's cost basis. Both taxes are collected in OPC. The buy tax rate is **0%**, and public buying is controlled by a feature switch. Ordinary wallet transfers are exempt from trading tax. [English market deck, slides 18–19](https://docs.google.com/presentation/d/19sdHEcaLFji-_1x3-bqHkw_PN0l7SqjGi3XHkViOnTM/edit)

![Claim fees and trading taxes are split between weighted distributions, Evangelist Captains, market management, ecosystem development, and market operations](../.gitbook/assets/opc-2026/en/fee-distribution.png)

Claim fees and trading taxes are allocated on the same basis: **30%** goes to eligible V4–V8 participants weighted by team volume, **10%** to qualified Evangelist Captains, **30%** to market management, **20%** to ecosystem development, and **10%** to market operations.

## Principal redemption and cycle exit

Fee-free principal redemption is available **10 days** after the latest deposit if the account is active and cumulative credited rewards are at most **50%** of the amount deposited in the current cycle. The redeemable value equals the cycle's deposits multiplied by **70%**, less cumulative credited rewards. For a 1,000 USDT deposit and 300 USDT in credited rewards, the formula gives 400 USDT in equivalent value. A new deposit resets the waiting period.

Once earnings counted toward the cycle reach **2.5 times** the amount deposited, the triggering settlement completes and new rewards stop accruing. Amounts already credited and existing installments follow the applicable claim rules. Airdrops are tracked separately. [English market deck, slides 20–23](https://docs.google.com/presentation/d/19sdHEcaLFji-_1x3-bqHkw_PN0l7SqjGi3XHkViOnTM/edit)
