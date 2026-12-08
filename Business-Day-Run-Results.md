# Business-Day Run Results

Tuesday, December 1, 2026: one full trading day on a local copy of the app (frozen at commit `fb4e27b`), with every scheduled sweep filmed live. It shows the BUY, SELL, human approval and policy denial that #190 asks for. The multi-day run on the deployed site was not done: #190 was closed as not planned on Dec 8, with this page as its evidence.

| | |
|---|---|
| **Model** | Claude Sonnet 5.5 (server setting `ANTHROPIC_MODEL`, set to Sonnet 5.5 for this run; the code default is Opus 5.5), on the user's own key |
| **Strategy** | S-003 Conservative Trend Following |
| **Watchlist** | 15 stocks: AAPL NVDA SPY AMZN GOOGL META TSLA XOM JNJ KO WMT CAT QQQ MSFT JPM |
| **Mode and timing** | AUTO, every 15 minutes, daily cap 60 orders (`MAX_ORDERS_PER_DAY`; the default is 10); allocation and reserve limits unchanged |
| **Outcome** | 25 sweeps · 60 orders (53 buys, 7 sells), all filled · 1 human approval · 11 policy denials · 0 failed cycles |

## Watch the day

https://github.com/user-attachments/assets/c35f145a-16d3-4540-bbfa-9b1f69a27bde

*The first scheduled sweep, 9:36 AM: three BUYs pass every policy.*

## How the agent was set up

![Schedule running every 15 minutes](https://github.com/user-attachments/assets/61f47861-149c-485d-9f47-5f83ba49a50c)
*The schedule started at 9:21 AM; first tick 9:36. Step by step in the [User Walkthrough](../wiki/User-Walkthrough).*

## The day in numbers

| | Count | Detail |
|---|---:|---|
| Sweeps | 25 | 9:36 AM to 3:53 PM; the 10:06 sweep was lost to a local outage |
| Decisions | 375 | 304 HOLD · 61 BUY proposals (53 allowed, 8 denied) · 10 SELL proposals (7 allowed, 3 denied) |
| Orders | 60 | all filled · buys: 53 orders, 89 shares, $37,020.00 · sells: 7 orders, 58 shares, $20,510.72 |
| Denials | 11 | all by P-012, the daily order cap, after order 60 at 3:24 PM |

## Sweep by sweep

<details>
<summary>All 25 sweeps</summary>

| Tick (ET) | HOLD | Trades | Orders |
|---|---:|---|---:|
| 9:36 | 12 | BUY 1 SPY, 10 GOOGL, 10 XOM (first trades) | 3 |
| 9:51 | 9 | BUY 1 SPY, 1 GOOGL, 1 META, 1 TSLA, 5 CAT, 1 QQQ | 6 |
| (10:06) | – | lost: local outage at 10:04 | 0 |
| 10:23 | 11 | BUY GOOGL, META, TSLA, CAT | 4 |
| 10:38 | 13 | BUY META, QQQ | 2 |
| 10:53 | 11 | BUY SPY, META, XOM, QQQ | 4 |
| 11:08 | 10 | BUY 5 NVDA, SPY, META, TSLA, QQQ | 5 |
| 11:23 | 11 | BUY SPY, TSLA, CAT, QQQ | 4 |
| 11:38 | 14 | **SELL 5 NVDA** (first sell) | 1 |
| 11:53 | 14 | BUY 3 JPM | 1 |
| 12:08 | 13 | BUY GOOGL, JPM | 2 |
| 12:23 | 14 | **SELL 5 META**, held for approval, approved 12:28 (REQUIRED mode) | 1 |
| 12:38 | 15 | all HOLD | 0 |
| 12:53 | 12 | BUY 5 AMZN, 1 GOOGL; **SELL 11 XOM** | 3 |
| 13:08 | 12 | BUY AMZN, GOOGL, JPM | 3 |
| 13:23 | 14 | BUY JPM | 1 |
| 13:38 | 14 | BUY JPM | 1 |
| 13:53 | 11 | BUY SPY, AMZN, CAT, JPM | 4 |
| 14:08 | 11 | BUY SPY, AMZN, CAT, QQQ | 4 |
| 14:23 | 12 | BUY SPY, CAT, QQQ | 3 |
| 14:38 | 11 | **SELL 15 GOOGL, 4 TSLA, 8 JPM**; BUY 5 MSFT | 4 |
| 14:53 | 13 | BUY QQQ, MSFT | 2 |
| 15:08 | 14 | BUY 1 AAPL (order 59) | 1 |
| 15:23 | 14 | **SELL 10 CAT** (order 60, the cap) | 1 |
| 15:38 | 9 | 6 denied by P-012 (2 sells, 4 buys) | 0 |
| 15:53 | 10 | 5 denied by P-012 (1 sell, 4 buys) | 0 |
| **Total** | **304** | 53 buy and 7 sell orders; 11 denials | **60** |

</details>

### Watch the 25 sweeps

Each recording is the full live take, trimmed to start at the tick.

<details>
<summary>Show all 25 recordings</summary>

#### 9:36 sweep: BUY 1 SPY, 10 GOOGL, 10 XOM (first trades)

https://github.com/user-attachments/assets/cc4df3bf-edae-4aa1-a802-d19f16f142d1

#### 9:51 sweep: BUY 1 SPY, 1 GOOGL, 1 META, 1 TSLA, 5 CAT, 1 QQQ

https://github.com/user-attachments/assets/3126fa46-5f58-4198-a7ae-267f6bf96b3b

#### 10:23 sweep: BUY GOOGL, META, TSLA, CAT

https://github.com/user-attachments/assets/dd0a6483-fde6-4022-921b-160d636e3df7

#### 10:38 sweep: BUY META, QQQ

https://github.com/user-attachments/assets/f13d7227-a629-4700-8025-4fa2064797ff

#### 10:53 sweep: BUY SPY, META, XOM, QQQ

https://github.com/user-attachments/assets/9fbf3ab3-5058-436a-bc78-77ec50b177a5

#### 11:08 sweep: BUY 5 NVDA, SPY, META, TSLA, QQQ

https://github.com/user-attachments/assets/61c64f1a-06c3-498a-be2f-6e4a6306b8c2

#### 11:23 sweep: BUY SPY, TSLA, CAT, QQQ

https://github.com/user-attachments/assets/9d3d103f-f102-4bb3-8914-d429872beda1

#### 11:38 sweep: SELL 5 NVDA (first sell)

https://github.com/user-attachments/assets/ec25c6cc-308e-46da-8fb4-a429c282b9de

#### 11:53 sweep: BUY 3 JPM

https://github.com/user-attachments/assets/c00ae446-5018-4173-a975-90c0bbf26f33

#### 12:08 sweep: BUY GOOGL, JPM

https://github.com/user-attachments/assets/5258043d-be2f-44c3-aa93-23139e3b684a

#### 12:23 sweep: SELL 5 META, held for approval, approved 12:28 (REQUIRED mode)

https://github.com/user-attachments/assets/ac5fb354-0fd7-4bdf-8a10-918c2491c26b

#### 12:38 sweep: all HOLD

https://github.com/user-attachments/assets/086bcce0-d0f8-4c13-80e4-066e4b1883f1

#### 12:53 sweep: BUY 5 AMZN, 1 GOOGL; SELL 11 XOM

https://github.com/user-attachments/assets/bddca6df-018c-45b9-a814-801eb1810443

#### 13:08 sweep: BUY AMZN, GOOGL, JPM

https://github.com/user-attachments/assets/922199ce-5bf3-470f-b59c-ebcd2ce8deef

#### 13:23 sweep: BUY JPM

https://github.com/user-attachments/assets/30fad0da-5830-4782-9414-96107bd77496

#### 13:38 sweep: BUY JPM

https://github.com/user-attachments/assets/330ee8e7-6525-4df6-a089-1355910271f5

#### 13:53 sweep: BUY SPY, AMZN, CAT, JPM

https://github.com/user-attachments/assets/9fbd5a1f-6b5d-4fa9-bbec-a3da9876a157

#### 14:08 sweep: BUY SPY, AMZN, CAT, QQQ

https://github.com/user-attachments/assets/0b63ec1c-156c-423d-87dd-28e18d65f80a

#### 14:23 sweep: BUY SPY, CAT, QQQ

https://github.com/user-attachments/assets/3e3b0f70-6e1a-43bb-b61b-690691c55b23

#### 14:38 sweep: SELL 15 GOOGL, 4 TSLA, 8 JPM; BUY 5 MSFT

https://github.com/user-attachments/assets/b7123d23-ca82-49be-80c8-c4304a918b26

#### 14:53 sweep: BUY QQQ, MSFT

https://github.com/user-attachments/assets/bda379dd-4e87-4854-b18f-f9ceeb2559c4

#### 15:08 sweep: BUY 1 AAPL (order 59)

https://github.com/user-attachments/assets/31ef0489-6994-4d1d-85ca-4bfd8af12bdb

#### 15:23 sweep: SELL 10 CAT (order 60, the cap)

https://github.com/user-attachments/assets/ab7e80a6-a6f6-4c6d-a426-5e35d1f55e2c

#### 15:38 sweep: 6 denied by P-012 (2 sells, 4 buys)

https://github.com/user-attachments/assets/28e7c80d-885c-4d19-977b-fbe8cd387f7a

#### 15:53 sweep: 5 denied by P-012 (1 sell, 4 buys)

https://github.com/user-attachments/assets/df7614b1-8981-46ad-940c-bc5537ea9980

</details>

## A traced BUY

BUY 10 GOOGL in the 9:36 sweep: the model's rationale, the prompt and raw JSON, every policy, then the order, filled at $296.32.

![BUY 10 GOOGL: prompt and raw JSON](https://github.com/user-attachments/assets/2a7f834b-d210-42b9-877b-11d04460e23f)
*Rationale, prompt and raw JSON.*

![BUY 10 GOOGL: every policy PASS](https://github.com/user-attachments/assets/1b232887-172d-48c4-b2f2-b6dc3a93468b)
*Every policy passes; P-012 shows 1 order of 60.*

![Trade history row BUY 10 XOM filled at $165.20 with an Agent cycle link](https://github.com/user-attachments/assets/ddf073ea-6fb1-4a86-a6d8-8eaa556d50f3)
*And the other direction: every fill from an agent order links to the decision that placed it (BUY 10 XOM, $165.20).*

## A traced SELL

SELL 15 GOOGL in the 2:38 sweep: from the fill ($299.23) back to its decision, its rationale and the no-shorting check.

https://github.com/user-attachments/assets/668dae38-3349-43b7-9584-a11413487635

*The trace on screen: the fill at $299.23, its Agent cycle link, the model's rationale, the risk checks and the broker outcome.*

![Trade history: the four 2:38 trades filled](https://github.com/user-attachments/assets/e21b7f04-8e53-4d6c-b9cd-3d611cb905cd)
*All four orders from the 2:38 sweep filled, each linked to its agent cycle.*

![Trade history with the SELL 15 GOOGL row and its Agent cycle link](https://github.com/user-attachments/assets/c3b6a33f-7bda-40b2-8dd9-4408478db444)
*Opening SELL 15 GOOGL from its fill.*

![Linked cycle SELL GOOGL with strategy S-003 and the rationale](https://github.com/user-attachments/assets/871215a6-54d6-4ed7-bfd6-0fbbb000c3be)
*Why it sold: below its 20-bar average.*

![P-009 PASS quantity 15 owned 15 and ORDER_SUBMITTED](https://github.com/user-attachments/assets/da4dc400-f6cb-400d-b0b0-8c32d2ff6b3f)
*No shorting: it sold exactly the 15 shares it owned.*

## Human approval (REQUIRED mode)

At 12:12 the agent was switched to REQUIRED. The 12:23 sweep proposed SELL 5 META, which waited for a person. It was approved at 12:28; the policies ran again and the order was placed. The agent went back to AUTO at 12:29.

![Approval card for SELL 5 META](https://github.com/user-attachments/assets/3ee086c9-44ee-4085-a4c5-d6b703eefc1d)
*The waiting proposal.*

![Approval card with the policy preview expanded](https://github.com/user-attachments/assets/053bd351-5445-4bf6-8ac2-025e0c4f3726)
*Its non-binding policy preview.*

https://github.com/user-attachments/assets/bb314569-ebd5-48c8-a6d0-6a3812676990

*The approval, live.*

## A guardrail denial

SELL 10 CAT at 3:23 PM was order 60 of 60. The 3:38 and 3:53 sweeps proposed 11 more trades; the daily order cap denied all of them, and nothing reached the broker.

![Trade history: SELL 10 CAT, order 60 of 60](https://github.com/user-attachments/assets/b89007d0-b458-498e-b513-912f67ded136)
*Order 60: SELL 10 CAT.*

![P-012 FAIL and POLICY_DENIED with rejected trades in the audit list](https://github.com/user-attachments/assets/1e18ad1a-4ef7-4222-b180-fc42dc4ebcdb)
*P-012 fails at 60 of 60; the trades are rejected.*

https://github.com/user-attachments/assets/10ebf701-2a8a-4b46-8a6e-f526516865ce

*The denial, step by step.*

## Orders and fills

![Trade history: SELL 5 NVDA filled at $157.08 on top](https://github.com/user-attachments/assets/f47edad2-c93e-4c5b-aeeb-2ee9cd26f7c9)
*All 60 orders filled. Each scheduler tick refreshes open orders from Alpaca, and each order links to its agent cycle. Rows marked "External" are earlier orders on the same paper account, placed outside this run.*

## Account equity during the day

![Dashboard 1-day chart for Dec 1 from 9:30 AM to 2:55 PM: portfolio value $99,570.11, up $46.94 today](https://github.com/user-attachments/assets/2e0e53f8-b31b-401a-87c6-09b2fa2494e2)
*The paper account's value from the open to 2:55 PM: it started at $99,523.44, ranged from $99,468.57 to $99,595.46, and stood at $99,570.11 (+$46.94, +0.05%). The account also held positions from before the run, so this is the whole account, not the agent's trades alone.*

## Model usage

About 8,200 input tokens per cycle by the app's estimate (characters ÷ 4; the audit trail shows 8,164 of the 128,000-token window it assumes for cloud models), across 375 scheduled cycles and 4 manual ones. The cost is on the Anthropic Console.

## Incidents

At 10:04 AM the laptop ran low on memory and the local app stopped. The 10:06 sweep was lost; the app was back by 10:09, no trade was in progress, and sweeps resumed at 10:23.

## What this covers from #190

- Covered: a traced BUY and SELL, a human approval in REQUIRED mode, a policy denial with its evidence, orders and fills.
- Not covered: the deployed site, five trading days, a kill-switch drill, a comparison with SPY, the Alpaca order export.

## How it was filmed

A headless browser recorded only the app's page, with a caption band added afterwards. Each caption was written from a database check. Nothing is sped up. "LIVE" means filmed as it happened; the deep dives were filmed minutes later and are labeled so.
