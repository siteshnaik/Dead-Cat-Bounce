# Dead Cat Bounce

A trading terminal crossed with a gritty street economy. Start with $10,000, trade stocks, futures and options, get liquidated, borrow from people you shouldn't, and claw your way back.

It is one HTML file with no dependencies, no build step and no network requests.

> All companies, news and money are fictional. This is a game, not financial advice.

## Play

Download `index.html` and open it in a browser. That's it.

The game saves itself in your browser and stops while its tab is hidden.

## Features

- **Two kinds of money.** Your bank account is safe and used for trading. Cash buys tips and street deals, but carrying more than $1,000 can get you robbed.
- **Ten companies in five sectors**, with live candlestick charts and bid-ask spreads.
- **Stocks, futures and options.** Futures go up to 50x leverage as you climb, with margin, stop-losses and liquidation. Options show live break-even, intrinsic value and time value.
- **News that moves prices.** Earnings, scandals, wars, pandemics and rumors. Some rumors are false.
- **Insider tips.** Some are true, some are duds and some are traps.
- **Debt and comebacks.** Compounding bank loans, a credit score, asset seizure and a loan shark. Going broke is never game over.
- **Six tiers**, from Street Rat to Tycoon, unlocking leverage, better banking and high-roller deals.
- **Ledger** with your biggest wins, worst liquidations and loan comebacks.

## Quick tips

- The most a futures position can lose is its margin plus fees. Higher leverage means a closer liquidation price.
- Chatter in the news is a hint, not a promise.
- Loan payments are due every 5 days. Miss two in a row and the bank seizes your assets.
- Debt counts against net worth, so borrowing never unlocks a tier.

## Controls

- **Space:** pause or resume
- **Esc:** close a dialog
- **Pause, 1x, 5x, 20x:** game speed. One game day lasts 60 seconds at 1x.

## Performance

Open **Settings** to pick a graphics preset:

| Preset | Chart FPS cap | Effects |
|---|---|---|
| Low | 15 | None, solid dark surfaces |
| Medium (default) | 30 | Glow, flashes, screen shake, rolling numbers |
| High | 60 | Everything, plus glass blur |

Each effect and the FPS cap can also be changed separately, and there is a reduce motion switch and an FPS counter. The simulation runs separately from drawing, so graphics settings never change the game's maths.

## Code

Everything is in `index.html`, in this order:

1. **CSS:** look and optional effects
2. **HTML:** the page shell
3. **Engine:** all game rules, with no page access or timers
4. **UI:** drawing, sound, settings, input and saving

Good places to start modding are near the top of the engine: `CO` (companies), `TIERS`, `TXT` (headlines), `DEALS` and `TIPSTERS`.

To start over, use **Settings > Reset game**.
