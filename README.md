# Gate.io Margin Trading: How Is Interest Charged, Should You Use Isolated or Cross Margin, and When Does a Position Get Liquidated? (Full Web and App Walkthrough)

Gate.io margin trading lets you put up part of a position yourself and borrow the rest, so a small balance controls a larger long or short. Interest starts the moment the borrow fills, is settled by the hour, and there is no fixed loan term: you repay whenever you want. The rate is not locked in when you open the trade. It updates hourly with market demand, and the pair page plus the order confirmation show what you would pay at that moment.

That combination suits a specific kind of trade: you want leveraged exposure to a coin, you expect to hold for a few hours or days, and you are willing to check the borrow rate before you commit. It fits poorly if you want a cost you can budget in advance, or if you plan to leverage a thin, low-liquidity altcoin for a quick move and never look at the interest line. The rest of this guide covers the account modes, the interest mechanics, the borrowing options, the liquidation differences, and the exact clicks on Web and in the app.

> **Most people placing a first leveraged order should use isolated margin, borrow manually, and size the position so a full liquidation would be annoying rather than damaging.** Isolated margin keeps one bad pair away from the rest of your balance, and manual borrowing means the clock starts when you decide to borrow, not when an order happens to fill.

👉 [Open a Gate account and start with an isolated margin position](https://bit.ly/GateVIP)

## The ways to trade with leverage at Gate, and who each one is for

Gate does not sell margin trading in tiers or monthly plans. What you choose between is an account mode and a product, and the meaningful differences are what counts as collateral and what gets sold if the trade goes wrong.

| Mode | What the margin covers | Best for | What to know | Start |
| --- | --- | --- | --- | --- |
| Isolated margin | Only the funds you move into that specific trading pair | A first leveraged trade, or a single directional bet on one coin | A liquidation affects the margin allocated to that pair, not your other balances | [Open an account](https://bit.ly/GateVIP) |
| Cross margin (portfolio margin account) | All assets in the margin account, shared across positions | Several positions at once, or using one balance as collateral across trades | A losing position can draw on collateral you set aside for something else; risk is managed at account level | [Open the margin trading page](https://www.gate.com/trade-new/BTC_USDT?ref=BVgVBl9c) |
| Perpetual contracts (USDT-M, BTC-M, USD-M) | Can share margin with cross margin inside the portfolio margin account | Directional exposure without borrowing and holding the coin itself | Contract margin settings live on the contract page, not the spot margin page | [Go to the trading page](https://www.gate.com/trade-new/BTC_USDT?ref=BVgVBl9c) |
| Demo trading | Virtual balance, no real funds | Rehearsing order entry before borrowing anything | Demo balances cannot be moved into your live account | [Create an account to practise](https://bit.ly/GateVIP) |

Interest on borrowed funds is charged hourly at the live rate shown on the pair page. There is no monthly subscription, no annual plan, and no fixed term to cancel. That single fact is why the borrow rate deserves more attention than the leverage number.

## How Gate charges interest on a margin loan

Interest begins accruing the instant a borrow succeeds, and it keeps running until you fully repay. Settlement happens on an hourly basis. A position held for 20 minutes still pays for a full hour, because any duration under one hour is counted as one hour. If you never borrow, you are never charged.

The rate moves. Gate updates borrowing rates hourly based on market demand, and charges hourly interest on the funds you actually borrowed. Two consequences follow. First, the rate on a pair when you open a position is not the rate you will pay three days later. Second, the cost of a leveraged hold depends heavily on which coin you borrow: major assets such as BTC and ETH sit at the cheap end, while thinner altcoins can carry borrowing costs many times higher, enough that a modest gain on a short hold gets eaten by interest.

One display detail trips people up. On the Web order confirmation you will see a field labelled **daily borrowing rate**. That is a presentation convention. The charging itself happens hourly, so do not budget as if interest is deducted once per day and then frozen. Read the field as "the current rate, expressed per day," and check the live rate on the pair page before you confirm.

There is no fixed loan period. Borrow and repay whenever you like, in full or in part, and interest stops once the loan is cleared.

👉 [Check the live borrow rate on the pair you want before confirming an order](https://www.gate.com/trade-new/BTC_USDT?ref=BVgVBl9c)

## Auto borrow vs manual borrow: who repays what, and in what order

Gate offers two borrowing routes and they behave quite differently.

**Auto borrow** is the default for most people. When you place an order and your available balance is short of the order size, the system borrows the difference for you at order time. Interest starts immediately on that borrow. When the order completes, the system repays the loan automatically using the coins it received, paying interest first and then principal in chronological order. It is convenient and it is what Gate recommends to new users, but it means the borrow starts whenever an order fills, including a limit order that fills at an hour you did not plan for.

**Manual borrow** puts you in control of timing and amount. Open the B/R panel, pick the trading pair, pick the coin, enter the amount, confirm. On a BTC/USDT pair, a bullish view means borrowing USDT to buy more BTC; a bearish view means borrowing BTC to sell. Nothing is borrowed until you say so, which makes it easier to check the rate first.

A practical split: use manual borrow when the rate matters to your decision, and auto borrow when you are already in a position and just want the mechanics handled. Either way, watch the repayment order. Interest is cleared before principal, so a partial auto-repayment reduces your accrued interest first and only then touches what you borrowed.

## Isolated, cross, and portfolio margin: the difference is what gets liquidated

In isolated margin, the margin is ring-fenced to one trading pair. If that position is liquidated, only the funds you allocated to that pair are affected. Your other balances stay where they are. That predictability is why it is the sane starting point.

In cross margin, every asset in your margin account acts as shared collateral across all positions. Nothing is ring-fenced, and a single bad trade can pull on collateral you mentally assigned elsewhere. The upside is capital efficiency: idle collateral in one corner of the account backs a position in another.

Gate's portfolio margin account goes a step further. Each coin is assigned an adjustment factor based on its liquidity, converted to a USD value, and then used to calculate account assets and position value under unified risk management. Inside a portfolio margin account, margin can be shared across Margin Trading (cross margin), BTC-M perpetuals, USDT-M perpetuals, and USD-M perpetuals. If you trade several instruments and want one collateral pool, that is the mode built for it. If you are placing one trade, it is more machinery than you need.

Whichever mode you pick, the failure case is the same in outline: if your margin ratio falls below the maintenance requirement, whether from a price move or from interest piling up on an unpaid loan, the position can be force-closed to repay the borrowed funds and the interest owed.

👉 [Open a small isolated position and watch how the margin ratio moves](https://www.gate.com/trade-new/BTC_USDT?ref=BVgVBl9c)

## Placing a margin trade on Gate Web, step by step

1. Log in with a verified account and make sure the spot account holds funds. Identity verification is a prerequisite for the workflow.
2. Click **Trade** in the top navigation and choose **Margin** from the dropdown.
3. In the Market panel on the left, select your trading pair. The official walkthrough uses GT/USDT as its example, and any pair listed there works the same way.
4. Click **Transfer** and configure the move: direction from spot to isolated margin, the trading pair, the coin, the amount, then confirm.
5. Borrow. Either tick the **Borrow** option while placing the order so the system covers the shortfall, or go to the assets section and click **Manual** to borrow GT or USDT yourself. The borrowing details then appear in the assets section.
6. Place the order. **Buy** opens a long, **Sell** opens a short. Set price and amount, or click a level in the order book, then submit.
7. Read the confirmation popup. It lists the amount, the price, the **borrow amount**, and the daily borrowing rate. The borrow amount is the number to check against your plan.
8. Track the order in Open Orders and cancel from there if you change your mind. Keep an eye on the margin ratio while it is live.
9. Close with **Close by Market** to exit and trigger auto-repayment, or use B/R for a manual repayment in full or in part.

## The same trade in the Gate app

1. Tap **Trade**, then **Spot**, then **Margin**.
2. Choose the pair. The app displays that pair's available leverage automatically, along with the B/R button for borrowing and repaying, the transfer icon for moving funds, and the chart and order tools in the bottom menu.
3. Tap the transfer icon, set the direction from spot to margin, choose the coin and amount, confirm.
4. Borrow through B/R, or skip it and let auto borrow handle the shortfall when the order goes in.
5. Choose Buy or Sell, set the price manually or tap a level in the order book, enter the amount, then tap **Margin Buy** or **Margin Sell** and confirm in the popup.
6. The confirmation step can be switched off with a checkbox. If you disable it, re-enable it later under the settings menu, Trading Settings, Order Confirmation.
7. Close with **Close by Market** for an automatic exit and repayment, or repay manually through B/R, choosing the pair, the coin, and the amount.

## What actually goes wrong, and the rules people miss

The obvious risk is the one the platform states plainly: leverage magnifies gains and magnifies losses, and a move against your position produces a magnified loss. Liquidation is the mechanism that enforces it, and interest is the slow version of the same pressure. An unpaid loan keeps accruing, and accruing interest itself nudges your margin ratio toward the maintenance threshold.

There is a restriction that surprises people at the worst moment. Before repaying, you can only transfer out the available balance that is not being used as collateral for your borrowings. To move everything back to your spot account, you have to clear every outstanding loan first. If you were counting on pulling funds out mid-trade, that plan does not work.

Gate also reserves the right to adjust margin trading parameters, including leverage ratios and borrowing rates, at any time, and product interfaces and fee structures can be updated. Screenshots and tutorials age; the live page is the authority.

The defensive habits are not exotic. Use stop-losses. Do not go all-in. Start with a position small enough that liquidation is survivable. Avoid trading on emotion, and check the margin ratio regularly rather than after the fact. If you want to rehearse the clicks first, Gate offers demo trading with virtual funds that cannot be moved into your live account, which is enough to learn the order flow before real coins are on the line.

## FAQ

**When does interest start?**
The moment the borrow succeeds, not when you place the order and not at the end of the day.

**Is there a fixed loan term?**
No. Borrow and repay anytime, with no fixed term, and interest stops when the loan is fully repaid.

**Can I repay early, or only in full?**
Both. Manual repayment through B/R supports full or partial amounts, and Close by Market closes the position with auto-repayment switched on.

**What happens if I never repay?**
The loan keeps accruing interest. If your margin ratio drops below the maintenance level because of price movement or accumulated interest, the position can be liquidated.

**Is isolated margin safer than cross margin?**
Isolated margin caps the damage to the funds you allocated to that one pair. Cross margin shares all margin account assets as collateral, which is more capital-efficient and also means one bad position can consume collateral backing the others. Safer is the wrong word; predictable is the right one, and isolated is more predictable.

**Where do I practise?**
Demo trading, with virtual balances that stay separate from your live account.

## Which route fits your situation

If you want to try leveraged trading for the first time, use isolated margin with manual borrow and a small position. You will see the interest line and the margin ratio move in real time, and a mistake stays contained.

If you trade one coin in one direction and hold for days, isolated margin still fits, provided you check the borrow rate on that specific coin first. Thin altcoins are where hourly interest quietly turns a winning trade into a flat one.

If you run several positions and want one collateral pool, including perpetuals alongside cross margin, the portfolio margin account is the mode that shares margin across Margin Trading (cross margin), BTC-M, USDT-M, and USD-M.

Before you confirm any order, do two things: read the borrow amount in the confirmation popup, and look at the live rate for that coin rather than the rate you remember. Then size the position so the liquidation price is a number you can live with.

👉 [Create your Gate account and place the first trade on isolated margin](https://bit.ly/GateVIP)
