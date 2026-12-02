# User Walkthrough

What a user does, screen by screen (recorded December 1, 2026). To run it locally, follow [`docs/demo-runbook.md`](https://github.com/sandhya1631/agentic-paper-trader/blob/main/docs/demo-runbook.md). Results of the recorded day: [Business-Day Run Results](../wiki/Business-Day-Run-Results).

## 1. Create an account and sign in

https://github.com/user-attachments/assets/cf4d1d04-e9bb-4f6e-b744-0d99a8409597

*New users start as viewers; an admin promotes them to operator with a database update (there is no role screen yet).*

## 2. Connect the Alpaca paper account

https://github.com/user-attachments/assets/c021fff6-fe84-463e-a8de-7389c116e10b

*Paper endpoints only. The keys are encrypted and never shown again.*

## 3. Connect your own Claude key (optional)

https://github.com/user-attachments/assets/f93504c6-5c19-4ef3-815e-8e70311522eb

*The agent's decisions then use this key, and it is billed for them.*

## 4. Choose the stocks, mode and strategy

https://github.com/user-attachments/assets/aebbd83d-3ca6-4a16-96e0-87414d3fece1

*Watchlist: preview a stock, add it, save (up to 20; changes are audited).*

https://github.com/user-attachments/assets/65f27fab-45f2-4d6a-bba3-98c864f6024e

*Approval mode: REQUIRED waits for a person, AUTO lets the policies decide, OBSERVE ONLY records without trading.*

https://github.com/user-attachments/assets/49d40f6e-2b12-4f82-b793-34378a6c7292

*Strategy: Conservative Trend Following.*

https://github.com/user-attachments/assets/61d5539a-e5c6-4057-98a7-8fbfc55a6cd9

*Trigger Now before the open: the data is stale, so the agent must HOLD.*

## 5. Start the schedule and watch it trade

![Schedule running every 15 minutes](https://github.com/user-attachments/assets/61f47861-149c-485d-9f47-5f83ba49a50c)
*Start schedule: every 15 minutes.*

![Dashboard on Dec 1](https://github.com/user-attachments/assets/9e86f87b-3895-43d7-8b57-42d6ccea5116)
*The dashboard updates every 15 seconds. Totals cover the account's whole history.*

https://github.com/user-attachments/assets/c35f145a-16d3-4540-bbfa-9b1f69a27bde

*A scheduled sweep, live.*

## 6. Read a decision

https://github.com/user-attachments/assets/668dae38-3349-43b7-9584-a11413487635

*Every fill the agent placed links to the decision behind it.*

## 7. Approve or reject

https://github.com/user-attachments/assets/bb314569-ebd5-48c8-a6d0-6a3812676990

*In REQUIRED mode each proposal waits here; approving re-checks every policy first.*

## 8. Positions and market data

![Holdings with allocation](https://github.com/user-attachments/assets/7df25fab-c373-4583-b9a9-339f2f811c14)
*Holdings and allocation.*

![Market data page, Nov 18](https://github.com/user-attachments/assets/b0315635-1af1-4662-93bc-c0fc300bf942)
*Market data (Nov 18, 2026).*

## 9. Stop or halt

To stop the agent, open Settings and press **Stop schedule** on the Autonomous schedule card; no more scheduled runs start until it is started again. To halt all trading at once, an admin turns on the **kill switch** in Settings and gives a reason. While it is on, every proposed trade is refused, and each switch on or off is recorded.

![Autonomous schedule card with the Stop schedule button](https://github.com/user-attachments/assets/61f47861-149c-485d-9f47-5f83ba49a50c)
*The Stop schedule button.*
