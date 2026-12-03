# VexBinder

**TradingView to MetaTrader bridge for MT4 and MT5.** Your TradingView alerts become trades on your
MetaTrader account in under 200 ms, with a cloud terminal included, so there's no Windows VPS to rent.

[Website](https://vexbinder.com) · [Docs](https://docs.vexbinder.com/getting-started/overview) ·
[Quick start](https://docs.vexbinder.com/getting-started/quick-start) ·
[Webhook payload](https://docs.vexbinder.com/reference/webhook-payload)

## How it works

1. Create an alert in TradingView from any indicator or Pine Script strategy.
2. Point its webhook at your VexBinder connection.
3. The VexBinder EA in MetaTrader opens, modifies or closes the trade on your broker account.

Run MetaTrader in our cloud terminal from the browser, on your own VPS, or on a Mac.

## What you get

- **MT4 and MT5**, any broker, including prop-firm accounts (check your firm's rules on automation)
- **Cloud terminal with every licence**: MetaTrader in your browser with the EA already attached
- **Stop loss and take profit sized by ATR** from the moment the trade opens
- **Hidden SL/TP**: the broker never sees your levels; the EA closes the trade when one is hit
- **Risk guards**: trading hours, days of the week, high-impact news filter, position limits
- **One alert, many accounts**: copy a signal to several MetaTrader accounts
- **A log for every alert**: timing for each hop (TradingView → VexBinder → MetaTrader → broker),
  and the reason whenever an alert is skipped
- **Manage from the app**: move a stop or close one or several trades, even from your phone

## Your account stays yours

VexBinder never receives your broker password. MetaTrader keeps it, encrypted, inside your own
terminal.

## Examples

[**tradingview-to-metatrader**](https://github.com/vexbinder/tradingview-to-metatrader): ready-to-use
TradingView alert messages for every action (open, close, partial close, move SL/TP, pending orders,
ATR stops, risk-based sizing) and Pine Script examples you can automate as they are.

## Guides

- [TradingView to MT5](https://vexbinder.com/blog/tradingview-to-mt5)
- [TradingView to MT4](https://vexbinder.com/blog/tradingview-to-mt4)
- [Set up TradingView webhook alerts](https://vexbinder.com/blog/tradingview-webhook-alerts-setup)
- [Copy trades to multiple accounts](https://vexbinder.com/blog/multi-account-trade-copying-tradingview)
- [Fix common MetaTrader automation errors](https://vexbinder.com/blog/fix-metatrader-automation-errors)

## Contact

contact@vexbinder.com · [Start a free trial](https://vexbinder.com/#pricing)

<sub>Trading involves risk. VexBinder executes your own signals and doesn't give trading advice.</sub>
