# ExitAnt HyperLiquid

Deploy this automated trading bot to **your own Render account** as a background worker. The bot runs from a prebuilt Docker image;
this repository contains **only the Render Blueprint (`render.yaml`)** — no source code. One repository per image tag (`exitant-hyperliquid-1` … `-6`).

**ExitAnt HyperLiquid** runs three strategies in one bot on one account, with the rules of the TanQuant backtest engine on the exchange's
own candles (daily, 4-hour or 1-hour — chosen in the bot):

- 🐢📈 **Larry Turtle** — the Turtle + Larry Connors RSI2 merge (also Turtle only or Connors only)
- 📐 **R-R** — the Fibonacci ladder of TanQuant's “R-R + Larry Turtle (combo)” screen (long)
- 🧩 **DCA** — the split buying of TanQuant's “Larry Turtle DCA (merge)” screen (long)

Run any one alone, any two, or all three on the same account. In the bot choose **🧩 Pick strategies (Larry Turtle · R-R · DCA)**, or copy a
TanQuant result with **“Copy bot setup”** from the combo or merge screen, paste it into the bot, and switch strategies on or off later under
**🔧 Change Settings → 🧩 Strategies on/off** (to run R-R or DCA without Larry Turtle, switch Larry Turtle off there). The shares of the account are
set in the same place: with Larry Turtle on, R-R and DCA each take 10–90% and Larry Turtle the rest; with it off, R-R and DCA split 100%.

### TanQuant standalone setups

Start with an empty setup and no pending orders. Paste the entire message including the version line and `#END`.

- **Fibo R-R** — send `/fibo` after the bot identifies the symbols. This opens the separate R-R wizard. Confirm each group separately. To return to the combined strategy menu, use `/integrated` after clearing the R-R configuration and resolving orders and positions. Only one engine can run at a time.
- **USA DCA** — review the up/down buy and take-profit percentages, the vault and the quarter-cut switch per asset before starting. With quarter cut off, insufficient cash skips the buy. This import supports TanQuant's single daily purchase. Custom split schedules are declined.

Standalone Fibo R-R uses its existing 0.05% order fee. The combined engine retains its 0.1% rate. Both use the marketer assigned to the image.

A paste alone never starts new orders. One-way venues cannot hold simultaneous opposing positions in the same contract.

## Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-hyperliquid-6)

```
https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-hyperliquid-6
```

1. Click the button (or open the link) and sign in to Render.
2. Render reads `render.yaml` and proposes **one background worker** with a **1 GB persistent disk** mounted at `/data`
   (settings, books and positions survive restarts and redeploys).
3. Enter the environment variables listed below. They are marked `sync: false`, so Render asks you for them on the deploy screen
   and stores them **only in your own Render account**.
4. Click **Deploy Blueprint** and wait for the first deploy to finish.
5. Open Telegram and send **`/start`** to your bot to begin setup.

## Before you deploy

- **A wallet used only by this bot**, with USDC deposited to Hyperliquid (Perps balance; USDC on Spot is not collateral — move it with Transfer).
  Do not run another bot or trade by hand on the same wallet: Hyperliquid keeps one position per coin, so the positions would mix, and another
  ExitAnt Hyperliquid bot on the same wallet would overwrite this bot's fee approval (see below). Larry Turtle, R-R and DCA all run inside this one bot.
- **The private key of that wallet** (`0x` + 64 hexadecimal characters; the `0x` is optional) — not the wallet address and not an API wallet.
  The key signs orders, the fee approval, the switch to the Manual account type and transfers between your own balances inside the bot; it never leaves the bot, and the bot never writes
  it to logs, files or Telegram. It sits only in your Render environment variable, so keep your Render account secure (2FA).
  **The bot never asks for a key in Telegram** — a message asking for one is not from the bot.
- **Account type: Manual** (the API calls it standard). On a Unified Account or Portfolio Margin account the bot switches it to Manual at the first
  start with the wallet signature and moves the USDC from Spot to Perps — only while no position or order is open (otherwise it tells you to close
  them first). To switch it yourself: on the Hyperliquid trade screen click the **Unified** button above the order form (next to Cross and the
  leverage) → **Account Type** → **Manual** → sign, then move USDC from Spot to Perps with **Transfer** — a Unified Account has no Spot ⇄ Perps
  transfer, only EVM.
- **Builder fee approval = the membership check.** At the first start the bot approves the ExitAnt builder fee for this wallet (up to 0.1% per trade,
  charged by Hyperliquid on each fill) and then confirms it with the ExitAnt server. Only the wallet's public address is sent, never the key.
  Without a confirmed approval nothing is traded.

## Environment variables

| Variable | What to enter |
|---|---|
| `HYPE_WALLET_API` | The **private key** of the trading wallet (`0x` + 64 hexadecimal characters) — not the wallet address |
| `TELEGRAM_BOT_TOKEN` | Bot token issued by [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_CHAT_ID` | Your own Telegram chat ID — the bot ignores every other sender |

Nothing else to configure: the exchange, trading mode and state-file location are built into the image.

## One position per symbol

Hyperliquid keeps **one position per coin** on an account (one-way). All strategies of this bot trade that one account — exchange
sub-accounts are not used — so the bot makes sure two strategies or two directions never fight over one position:

- R-R and DCA buy **long only**. A symbol runs long *or* short: the “Both” direction is not offered, and the Turtle + Connors merge is long only.
  R-R and DCA can be added only while every Larry Turtle line runs long — the bot says why otherwise.
- A setting that would open the opposite side of a position the bot holds — in the wizard, in a pasted setup text or under 🔧 Change Settings — is
  refused with the reason and what you can do instead (keep the direction, change it after the position closes, or remove the symbol with
  “➖ Remove symbol” — the bot lets go and the position stays on the exchange).
- While trading, an entry is skipped (and you are told once) whenever the same symbol holds the opposite side, in the bot's books or on the exchange.
- Strategies on the same symbol and side share that one exchange position. The bot keeps each strategy's quantity in its own books and closes only
  that quantity; after a restart it reconciles the books with the exchange position. A quantity it did not open is left alone and reported, and
  Connors entries wait until it is gone.
- **Do not trade the same symbol by hand or with another bot on this account** — the exchange would merge it into the bot's position.

## Important

- **Keep the instance count at 1.** Two instances cause a Telegram `getUpdates` conflict.
- Render **background workers have no free plan** — choose Starter or higher.
- **The bot trades live from the first start.** Begin with a small allocation and watch one full cycle on your account before scaling up.
- The smallest order on Hyperliquid is 10 USDC.
- **A restart continues by itself.** With saved settings the bot resumes trading after every restart or redeploy without asking; to stop it,
  suspend the service in Render.

⚠️ Futures trading carries a very high risk of loss. Backtest results do not guarantee future returns.

---

Blueprint spec: <https://render.com/docs/blueprint-spec> · Prebuilt images: <https://render.com/docs/deploying-an-image>
