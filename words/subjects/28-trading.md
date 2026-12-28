# Trading

Test a rule before real money. 36 words.

## Start with these

### Backtest

Instead of: would this have worked?
Meaning: Running a trading rule on old prices.
Use it when: Before you risk real money on a rule.
What you get: You see how it behaved before risking money.
Say: Buy when the price crosses its 50 day average. Backtest this rule on 3 years of data. Show every trade, not only the total.

### Slippage

Instead of: the real result was worse
Meaning: The gap between the price you wanted and the price you got.
Use it when: Your test looks better than real life.
What you get: The test stops being too hopeful.
Say: Add 0.05% slippage and real fees to every trade, then run it again.

### Look-ahead bias

Instead of: the results are too good
Meaning: Using information that you couldn’t have known yet.
Use it when: Your test wins almost every time.
What you get: You remove the most common lie in a test.
Say: Check the code for look-ahead bias. Each signal may use only candles that have closed.

### Overfitting

Instead of: it works only on old data
Meaning: A rule shaped so tightly to the past that it fails on new days.
Use it when: You changed settings until it looked good.
What you get: You don’t trust a perfect line.
Say: Check for overfitting: change each setting by 20% and show how the result moves.

### Walk-forward

Instead of: test it properly
Meaning: Tune on one period, test on the next, then move ahead and repeat.
Use it when: You want to know if it works on new data.
What you get: It’s closer to real trading, with days the rule has never seen.
Say: My rule has two settings. Run a walk-forward test: tune on 6 months, test on the next 2, and repeat.

### Drawdown

Instead of: how bad can it get?
Meaning: The fall from the highest point to the lowest point after it.
Use it when: You only look at the profit.
What you get: You know the pain before you feel it.
Say: Show the worst drawdown, how long it lasted, and how long it took to recover.

### Position sizing

Instead of: how much should I put in?
Meaning: Deciding how big each trade is.
Use it when: You don’t know how big a trade should be.
What you get: One bad trade can’t finish the account.
Say: Work out the position sizing if I risk 1% of ₹1,00,000 with a stop 4% away.

### Risk-reward ratio

Instead of: is it worth it?
Meaning: What you could lose compared to what you could gain.
Use it when: Your wins are small and your losses are big.
What you get: You see if winning less than half the time can still work.
Say: I attached my trades. Add the risk-reward ratio to every trade in this list.

### Expectancy

Instead of: do I win overall?
Meaning: The average result of one trade after many trades.
Use it when: You win often and still lose money.
What you get: One honest number that joins win rate and size.
Say: Work out the expectancy from these 200 trades, after fees.

### Funding rate

Instead of: why am I paying every few hours?
Meaning: A small payment between buyers and sellers on perpetual futures.
Use it when: You keep a perpetual futures trade open for days.
What you get: You count a cost that many people forget.
Say: Include the funding rate in this test, and show how much it added or took away.

## Orders and market

### Limit order

Instead of: buy at this price only
Meaning: An order at your price or better.
Use it when: You pay too much on entry.
What you get: You control the price.
Say: I trade crypto futures with a small account. Rewrite the bot to use a limit order, and say what happens if it isn’t filled.

### Market order

Instead of: buy now
Meaning: An order filled at once at the best price there.
Use it when: You must get in or out fast.
What you get: Speed, but not a sure price.
Say: When does a market order cost more than it saves? Use my order size.

### Stop loss

Instead of: get out if I’m wrong
Meaning: An exit set before you enter.
Use it when: Before every trade.
What you get: A bad trade stays small.
Say: I trade crypto futures with a small account. Add a stop loss that sits on the exchange, not only in the bot.

### Take profit

Instead of: close it when I win
Meaning: An exit at your target.
Use it when: You hold winners too long.
What you get: You don’t give it all back.
Say: I trade crypto futures with a small account. Add a take profit at 2 times the risk, half the size.

### Trailing stop

Instead of: follow the price up
Meaning: A stop that moves with the price.
Use it when: Trends run further than your target.
What you get: You keep part of a big move.
Say: I trade crypto futures with a small account. Test a trailing stop of 2% against a fixed target.

### Liquidity

Instead of: can I sell it easily?
Meaning: How easily you can trade without moving the price.
Use it when: You trade small coins.
What you get: You can always get out.
Say: I trade crypto futures with a small account. Check the liquidity for my size at 3 AM, not only at noon.

### Bid-ask spread

Instead of: I lose the moment I buy
Meaning: The gap between buy and sell prices.
Use it when: You trade often.
What you get: You count the hidden cost.
Say: I trade crypto futures with a small account. Add the bid-ask spread to the cost of every trade.

### Order book

Instead of: who wants to buy and sell?
Meaning: The list of waiting orders.
Use it when: Your size is big for the market.
What you get: You see how deep the market is.
Say: Read this order book and tell me how far ₹5 lakh would push the price.

### Volatility

Instead of: it moves too much
Meaning: How much the price jumps.
Use it when: The same stop is too tight on some days.
What you get: You set size and stops better.
Say: I trade crypto futures with a small account. Measure volatility with ATR and set the stop from it.

### Leverage

Instead of: trade with more than I have
Meaning: Borrowed size on a small amount.
Use it when: You use futures.
What you get: Bigger wins and bigger losses.
Say: I trade crypto futures with a small account. Show what 5 times leverage does to a 10% move against me.

### Liquidation price

Instead of: when do they close me?
Meaning: The price where the exchange closes your trade.
Use it when: You use leverage.
What you get: You never reach it by surprise.
Say: I trade crypto futures with a small account. Work out the liquidation price for this trade, with fees.

### Support and resistance

Instead of: it always stops there
Meaning: Prices where moves often stopped before.
Use it when: You draw lines by feeling.
What you get: You see where others may act.
Say: I trade crypto futures with a small account. Write a clear rule for support and resistance, so code can test it.

### Market regime

Instead of: it stopped working
Meaning: The kind of market now: trending, flat or wild.
Use it when: Your rule wins for months, then dies.
What you get: A rule runs only where it fits.
Say: I trade crypto futures with a small account. Split the results by market regime: up, down, flat.

## Test and survive

### Out-of-sample

Instead of: test it on new data
Meaning: Data the rule has never seen.
Use it when: You tuned your settings.
What you get: You see its real strength.
Say: I have a trading rule and 3 years of data. Keep the last 8 months out-of-sample and test them only once.

### Sharpe ratio

Instead of: is the profit worth the stress?
Meaning: Return compared with how much it shakes.
Use it when: You compare two rules.
What you get: A fair way to compare rules.
Say: I have a trading rule and 3 years of data. Give the Sharpe ratio after costs, and how you made it yearly.

### Win rate

Instead of: how often do I win?
Meaning: The share of trades that make money.
Use it when: You feel good about winning often.
What you get: You see it isn’t everything.
Say: I have a trading rule and 3 years of data. Show the win rate next to the average win and average loss.

### Profit factor

Instead of: do wins beat losses?
Meaning: Money won divided by money lost.
Use it when: You compare tests.
What you get: One quick health number.
Say: I have a trading rule and 3 years of data. Give the profit factor for each year, not only the total.

### Monte Carlo simulation

Instead of: what if I’m unlucky?
Meaning: Mixing the trades thousands of times.
Use it when: Your test shows only one path.
What you get: You see bad luck before it comes.
Say: I have a trading rule and 3 years of data. Run a Monte Carlo simulation: the worst drawdown in 95% of 5,000 runs.

### Survivorship bias

Instead of: I tested only coins that still exist
Meaning: Forgetting the ones that died.
Use it when: You test old data with today’s list.
What you get: Your test stops lying.
Say: I have a trading rule and 3 years of data. Is there survivorship bias in my coin list? How do we add dead coins?

### Benchmark return

Instead of: is it better than just holding?
Meaning: The result of simply buying and holding.
Use it when: Your rule makes money in a rising market.
What you get: You know if the work pays.
Say: I have a trading rule and 3 years of data. Compare it with the benchmark return of holding Bitcoin, at the same risk.

### Paper trading

Instead of: try it without money
Meaning: Live trading with fake money.
Use it when: The test looks good.
What you get: You find bugs for free.
Say: I have a trading rule and 3 years of data. Plan 4 weeks of paper trading: what to log, and what result means stop.

### Hedging

Instead of: protect me if it falls
Meaning: A second trade that wins when the first loses.
Use it when: You must hold through a risky event.
What you get: Smaller shocks.
Say: Explain hedging this position, and what it costs each day.

### Diversification

Instead of: don’t put it all in one
Meaning: Spreading over things that move differently.
Use it when: You hold many similar coins.
What you get: One loss doesn’t end you.
Say: Check my diversification: how closely did these 5 coins move in the last crash?

### Kill switch

Instead of: stop the bot now
Meaning: One button that closes all and stops.
Use it when: A bot trades real money.
What you get: A bug can’t empty the account.
Say: I have a trading rule and 3 years of data. Add a kill switch: stop at a 5% loss in a day, close all, message me.

### Trade journal

Instead of: why did I take that trade?
Meaning: A note for each trade and its reason.
Use it when: You repeat the same mistakes.
What you get: You see your own habits.
Say: Make a trade journal form with 7 fields. No more.

### Mean reversion

Instead of: it always comes back
Meaning: The idea that price returns to its average.
Use it when: A market moves sideways.
What you get: You know when it can fail.
Say: I have a trading rule and 3 years of data. Test a mean reversion rule, and show the trades where it never came back.
