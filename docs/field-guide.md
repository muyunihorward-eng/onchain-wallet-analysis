# Field Guide: Reading a Wallet Report

*What every heading and number in the on-chain wallet analyzer means, with real examples from my own runs. The example wallet is a well-known public Ethereum address. All figures are a November 2026 snapshot and will have moved since. This is interpretation, not financial advice.*

*Two snapshots appear in this guide. The figures in sections 3 to 5 and the first worked examples come from the first snapshot, which matches my first article. The slippage examples in sections 6, 8 and 13 come from a later snapshot, which matches my second, so a few holdings (SNOWMOON, for one) show different values. Both are real runs.*

## 1. How to use this guide

A number is only useful if you can say what it measures, what it does not tell you, and what you would check next. For every term below, aim to answer those three questions in two plain sentences, with no jargon. If you can do that, you can explain it to a client.

Three habits run through the whole guide:

- **Name the source.** Say whether a number came from GoldRush, DEX Screener or my own rules.
- **Name the time.** Prices move every minute, so every figure is a snapshot.
- **Separate fact from judgment.** A balance is a fact. Verified and unverified are judgments.

## 2. Where the numbers come from

| Source | What it supplies | Blind spots |
| --- | --- | --- |
| GoldRush (balances endpoint) | What the wallet holds, an amount, a price per token, a spam flag | Prices can be missing, stale, or based on very thin markets |
| DEX Screener | The trading pools for a token, how much money sits in them, a second price | Only covers pools it indexes, and says nothing about tokens traded elsewhere |
| My own rules | Verified vs unverified, the sale ceiling, the slippage estimate, the status labels | They are judgments and thresholds I chose, not industry standards |

When a client asks why a number is what it is, the first answer is always which of these three it came from.

## 3. The holdings table, field by field

| Field | Plain meaning | Careful |
| --- | --- | --- |
| Holdings returned | How many different tokens the provider reported for the wallet (3,519 in my latest run) | Not the number of valuable tokens. Most are junk airdrops. |
| Symbol and name | The label the token's creator chose, such as ETH or USDC | Anyone can pick any label. This wallet holds several different tokens that all call themselves ETH or DAI. |
| Contract address | The token's unique address on the chain, which is its real identity | The only reliable way to tell the real USDC from a copy. Always match on this, never on the name. |
| Amount | The balance in human units | The raw balance divided by 10 to the power of the token's decimals. Example: ETH's raw balance of 5799552412593029130 with 18 decimals is 5.799552 ETH. |
| Price | The provider's USD price for one token | The price of the last trades it saw. It says nothing about how many tokens you could sell at that price. |
| Value | Amount times price | A paper value. Reasonable for ETH, fiction for an illiquid token. |
| Spam flag | The provider marks known spam tokens | Not flagged does not mean safe. WHITE, SNOWMOON and MOODENG all passed the filter. |
| Native token | The chain's own coin, used to pay fees (ETH on Ethereum), stored under a placeholder address of 0xeeee...eeee | My first version missed this and filed the wallet's real ETH under unverified. |
| Type | The provider's category, such as cryptocurrency or stablecoin | A label, not a guarantee. |
| n/a (no price) | The provider has no price for this token | Not zero. In my latest run 2,485 of 3,519 holdings (about 70%) had no price, which is normal for a wallet full of junk. |
| Last transferred | When the token last moved in or out of the wallet (in the raw data, not the report) | Useful for spotting dormant or freshly airdropped tokens. |

## 4. Verified and unverified

Verified means the token is the chain's native coin, or its contract address is on a short list I trust: WETH, USDC, USDT, DAI, WBTC, ENS, stETH, LINK, UNI and AAVE. Unverified means everything else.

Read the two labels carefully:

- **Verified** means I recognize this contract. It does not mean the token is a good investment.
- **Unverified** means I do not recognize it, so I do not trust its price. It does not mean the token is fake. FOLD, OMG and TORN look like real projects and are simply not on my list.
- The list is short and covers Ethereum only. On other chains, only the native coin counts as verified.

In the example wallet: verified $16,445.32, unverified $468,183.88.

## 5. The totals

| Total | What it is | Careful |
| --- | --- | --- |
| Raw total ($484,629.20) | Every priced holding at provider prices, added up | The number a naive viewer shows. Do not quote it alone. |
| Verified total ($16,445.32) | The part of the wallet whose prices I would defend | A statement about trust, not a promise that you could sell at that price. |
| Unverified total ($468,183.88) | Paper value of everything else | Reported, not trusted. |
| Unverified share (96.6%) | Unverified divided by raw | When this is high, the headline total rests on prices nobody should rely on. |
| Max proceeds ($133,616.35 for the top five) | The most the pools could ever pay out for the tokens I checked, against $461,996.61 on paper | A ceiling, not an estimate. Real sales get less. |
| Upper-bound total ($150,061.67) | Verified total plus the max proceeds of the checked tokens | Leaves out the unchecked tail of smaller holdings. Treat it as an order of magnitude, not a precise figure. |
| Estimated proceeds ($152,272 for seven of ten checked tokens) | The sum of the slippage estimates for the tokens the model could read, against a ceiling of $218,068 for the same seven (later snapshot) | Leaves out the tokens it could not read, and starred estimates are unreliable. |

## 6. The liquidity block

**Pool liquidity** is the total USD sitting in the trading pools where the token is the base asset. A pool holds two assets, so this figure counts both sides.

**Max proceeds** is the lower of two things: the paper value, and half the pool liquidity. Half, because selling a token into a pool can only draw out the other asset, which is roughly half of the pool's value. It ignores slippage and fees, so it is a ceiling.

**Est. proceeds** is what the slippage model says selling the whole holding would fetch. It treats each pool as a fixed-product pool (section 7), takes a 0.3% trading fee, and splits the sale across pools. **Impact** is how far the average sale price falls below the pool's starting price, fee included. In a later snapshot SNOWMOON's ceiling was $84,756 and its estimate $53,545, with 63% impact.

**A star next to an estimate** (an asterisk in the tool's output) means the model could read less than half of that token's pool liquidity, because the rest sits in pools it skips, such as concentrated-liquidity pools, or cannot read. Treat starred estimates as unreliable. They are more often too low, because skipped pools would add depth, but they can be off for other reasons: TORN's estimate came out above its paper value because the exchange price was a little higher than the feed's. **n/a** means there was no pool the model could read, which is not the same as unsellable.

**Status** compares the paper value with that ceiling:

| Status | Rule I use | Plain meaning |
| --- | --- | --- |
| ILLIQUID | Paper value is at or above the ceiling | The pools could not pay the paper value even in theory |
| THIN | Paper value is at least 10% of the ceiling | Selling would move the price a lot |
| OK | Below 10% of the ceiling | The position is small next to the pool, so the value is plausible |
| NO\_POOL | DEX Screener found no pool with this token as the base | Not proof that no market exists anywhere |
| ERROR | The lookup failed | Say nothing about this token yet |

The 100% and 10% thresholds are my own rules of thumb. They are not an industry standard, and you should say so.

**Price difference** is the provider's price minus the DEX price, as a percentage of the DEX price. A small gap, like WHITE's 0.91%, means the two sources agree. A large one, like ZC's 40.84%, means they disagree, and you should find out why before trusting either. Agreement does not make a value real: WHITE's price was right and its value was still fiction.

**Warnings** are plain rules. One token above half of the unverified value triggers a concentration warning, and so do the three largest unverified holdings together when they pass 75% of it (87% in a later snapshot: WHITE, SNOWMOON and LIT). The three-token rule is steadier, because a single token's share can drift across the 50% line between runs. An unverified share above half triggers a warning not to quote the raw total.

## 7. Ideas behind the numbers

### Why price times quantity is not a sale price

A price is what the last small trade paid. Selling a large amount pushes the price down as you sell. Most tokens trade in pools that follow a simple rule: the two reserves multiplied together stay constant. A toy pool with 1,000 tokens and $1,000 (price $1, fees ignored) shows the effect:

| You sell | You receive | Average price you got |
| --- | --- | --- |
| 100 tokens | $90.91 | $0.91 |
| 1,000 tokens | $500.00 | $0.50 |
| 10,000 tokens | $909.09 | $0.09 |

The more you sell relative to the pool, the worse your average price, and you never get the whole pool.

### Slippage

The gap between the price you expected and the average price you actually got, caused by your own order moving the market. The tool now estimates it (section 6): each pool is treated as a fixed-product pool, a 0.3% trading fee is taken, and the sale is split across pools. Concentrated-liquidity pools are skipped and price moves during the sale are ignored, so the result is an estimate, not a quote. Max proceeds remains a ceiling.

### Spam, unverified and scam are different words

- **Spam:** flagged by the provider as junk.
- **Unverified:** not on my trusted list, and possibly legitimate.
- **Scam:** designed to take money. Nothing in this report proves that a token is one.

### Decimals

Tokens store balances as whole numbers, and the decimals value says where to put the decimal point. Forget it and a balance is off by a factor of a trillion or more.

### Stale and missing prices

The raw data can carry a 24-hour-old price next to a missing current one. During a pricing outage, ETH had an empty current price while yesterday's was still there. The tool now refuses to show totals when none of the well-known assets has a price, because a missing price is not a zero.

## 8. Worked examples from my runs

| Token | Paper value | Pool liquidity | Ceiling | Status |
| --- | --- | --- | --- | --- |
| WHITE | $301,485 | $2,450 | $1,225 | ILLIQUID |
| SNOWMOON | $90,772 | $131,340 | $65,670 | ILLIQUID |
| MOODENG | $57,552 | $293,830 | $146,915 pool side, so capped at $57,552 | THIN |
| FOLD | $7,357 | $1,306,962 | $653,481 pool side, so capped at $7,357 | OK |
| OMG | $4,830 | $3,624 | $1,812 | ILLIQUID |

- **WHITE.** The price agrees with DEX Screener within 1%, yet the pool holds about $2,450. The paper value is roughly 246 times the ceiling. The price was right and the value was fiction.
- **SNOWMOON.** Its paper value is about 69% of the whole pool's liquidity, so selling it all would crash the price long before the ceiling was reached.
- **MOODENG.** Marked THIN, with a ceiling equal to its paper value only because the pool is large enough to cap it there. A sale this size would still move the price a great deal, which is why the ceiling is not an estimate.
- **FOLD.** Marked OK because the position is about 1% of what the pool could pay out. This is what a plausible value looks like.
- **The ETH bug.** My first version put the wallet's real ETH in the unverified column. It was found only by running the tool on real data and noticing that the most obvious asset was in the wrong place.
- **The outage.** GoldRush once returned all 3,519 holdings with a success status and every price empty. The tool added up empty prices and showed $0. It now stops and says prices are unavailable.

**With the slippage model.** In a later snapshot, the ten largest unverified holdings showed $612,088 on paper and an old ceiling of $226,393. For the seven tokens the model could read, the ceiling was $218,068 and the estimate $152,272, about 30% lower again.

| Token | On paper | Old ceiling | Estimate | Price lost to the sale |
| --- | --- | --- | --- | --- |
| SNOWMOON | $161,213 | $84,756 | $53,545 | 63% |
| MOODENG | $59,513 | $59,513 | $42,676 | 29% |
| OMG | $4,679 | $1,863 | $1,340 | 72% |
| SPDG | $862 | $862 | $850 | 4% |

- **SNOWMOON.** The estimate is about a third of the paper value.
- **MOODENG.** The old ceiling showed the full paper value, because the pool is large enough that half of it exceeds the holding. The model says about 29% of the price would be lost to the sale.
- **SPDG.** The holding is small next to its pool, so only about 4% is lost. This is what a believable value looks like.
- **LIT (starred).** My liquidity status calls it OK, because the holding is small next to $1.7 million of pool liquidity. The model, reading only part of that liquidity, says about 27% would be lost. Two honest views disagree, and the right answer is to say so.
- **WHITE (starred).** The model's $141 is not reliable, because it read very little of the liquidity. The old ceiling of $1,126 is already under 0.4% of its $306,891 paper value, so the conclusion does not rest on the model.
- **TORN (starred).** The estimate of $867 is above its $854 paper value, because the exchange price is a little higher than the feed's.
- **FOLD and ZC.** No estimate (n/a): there was no pool the model could read.

## 9. Seven questions to ask of any wallet report

1. Which source did the numbers come from, and at what time?
2. What is the total made of? Show the top three holdings and their share.
3. How much is verified and how much is unverified?
4. For the biggest unverified holdings, how deep are the pools compared with the position?
5. Do two sources agree on the price?
6. Do any holdings lack prices, and is that normal for this wallet?
7. Is an unverified token fake, or just unlisted? Say which you know and which you do not.

## 10. What this report cannot tell you

- **Whether a token can be sold at all.** Some tokens, often called honeypots, can be bought but not sold. Pool size alone cannot reveal that.
- **How a sale would execute:** price movement while selling, interference by other traders (a form of MEV), and any pool the slippage model skips.
- **Liquidity outside the pools DEX Screener covers,** or on other chains.
- **Who owns the wallet,** why they hold what they hold, or what they will do next.
- **Tax or legal status.**
- **Where the price is going.** Nothing here predicts. Do your own research (DYOR).

## 11. Saying it to a client

| Instead of | Say |
| --- | --- |
| Your wallet is worth $484,629. | The price feed adds up to $484,629, but only about $16,445 of that rests on tokens I can verify. |
| This token is a scam. | I cannot verify this token, and the pool behind it could not absorb a sale near the quoted price. |
| WHITE is worth $301,485. | At the quoted price it is $301,485 on paper. The pool behind it holds about $2,450, so you could not sell anywhere near that. |
| You should sell this. | Here is what the data shows and what it cannot show. The decision is yours. |
| The wallet is worth zero. | The data provider returned no prices this time, so I cannot give a total. |
| You could sell SNOWMOON for $161,213. | That is its paper value. The pools could pay at most about $84,756, and my slippage estimate is about $53,545, so I would treat it as roughly a third of the paper value and not a number to count on. |

Four rules to keep: state the source and the time, separate what the data says from your judgment, never predict, and never tell anyone what to buy or sell.

## 12. A wider on-chain glossary

- **Address or wallet:** an account on a chain, identified on Ethereum by a long string beginning 0x. Anyone can look at its holdings.
- **Airdrop:** tokens sent to many wallets for free. Some are genuine rewards, and many are spam.
- **AMM (automated market maker):** an exchange design where trades happen against a pool of tokens instead of between individual buyers and sellers.
- **Block height:** the number of the latest block the data reflects. It tells you how fresh a snapshot is.
- **Chain:** a blockchain network, such as Ethereum or Base.
- **Concentrated liquidity:** a pool design (used by Uniswap v3 and similar) where liquidity sits in chosen price ranges. It makes simple constant-product estimates less accurate.
- **Contract address:** the address of a token's or application's code on the chain.
- **DEX:** a decentralized exchange, where trades run through smart contracts.
- **FDV and market cap:** market cap is price times circulating supply, and FDV (fully diluted valuation) is price times total supply. For thinly traded tokens, both are headline numbers that nobody could realize.
- **Gas:** the fee paid in the chain's native coin to run a transaction.
- **Honeypot:** a token that can be bought but not sold.
- **Liquid staking token (stETH):** a token that represents staked ETH and stays tradable.
- **Liquidity pool:** the pot of two tokens that a DEX trades against.
- **MEV:** profit that other participants extract by ordering or inserting transactions around yours.
- **Rug pull:** developers draining a project's liquidity and leaving holders with nothing.
- **Stablecoin:** a token that aims to hold a fixed value, usually $1. It can fall off its peg.
- **TVL (total value locked):** the value deposited in a DeFi protocol. Useful for assessing protocols, not a wallet measure.
- **Wrapped token (WETH):** a token that represents another asset one-to-one so that smart contracts can use it. Receipt tokens such as aWETH, from Aave deposits, are a related idea.

## 13. Test yourself

**1. A wallet shows $1 million and 98% of it is one unverified token. What do you tell the client first?** That the total depends almost entirely on one price I cannot verify, and that before quoting it I would check how deep the pools are compared with the holding.

**2. WHITE's price matches DEX Screener within 1%. Is its value real?** No. Agreement shows the price is consistent, not that ten billion tokens could be sold at it. The pool holds about $2,450.

**3. What does n/a mean in the price column?** The provider has no price for the token. It does not mean zero.

**4. A token is not flagged as spam. Is it safe?** Not necessarily. It only means the provider has not flagged it. WHITE, SNOWMOON and MOODENG together were about $450,000 of paper value in my latest run, and none was flagged.

**5. Why match tokens on contract address and not on name?** Creators choose names, and copies exist. This wallet holds several different tokens that all call themselves ETH or DAI.

**6. Every price comes back empty. What is the right answer?** Report that the data feed returned no prices and give no total. Zero is not a price.

**7. Max proceeds for SNOWMOON is $65,670. Could you sell for that?** Probably not. It is a ceiling that ignores slippage and fees, and the position is large next to the pool.

**8. An estimate carries a star. What does that mean, and can you quote it?** The model could read less than half of that token's pool liquidity. Do not quote it as a figure. Say it is unreliable, and say why.

**9. My liquidity status says OK, but the slippage model says 27% would be lost. Which is right?** Neither tells the whole story. The status compares the holding with total pool liquidity, while the model reads only the pools it understands. Tell the client that both views exist and why they differ. LIT was the example.
