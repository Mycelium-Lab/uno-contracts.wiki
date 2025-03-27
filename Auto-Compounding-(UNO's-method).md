# Auto-Compounding (UNO's Method)

UNO.farm employs an automated approach to maximizing Annual Percentage Yield (APY) by systematically compounding the profits derived from yield farming and liquidity mining.

## How UNO's Auto-Compounding Works:

![Auto-Compounding](https://i.imgur.com/PP6fWPE.png)

### Step 1: Stake LP Tokens in UNO Pool  
Investors stake their Liquidity Provider (LP) tokens directly into UNO's dedicated fund pool.  
Alternatively, investors can stake native reward tokens earned from other farms into the UNO fund pool.

### Step 2: Automated Reinvestment  
![Optimal reinvest time](https://i.imgur.com/GxaBpZN.png)
UNO automatically manages reinvestments to compound interest at optimal intervals.  
The reinvestment intervals are strategically calculated based on:
- Gas fees (transaction costs)
- Pool saturation (liquidity availability)
- Allocated funds (investor deposits)

### Optimal Reinvestment Interval Formula  
Reinvestment intervals are calculated using the following parameters:

\[
F(M, T, X, G)
\]

- **M** = Initial deposit  
- **T** = Reinvestment interval  
- **X** = Return per second as a percentage of the initial deposit  
- **G** = Current price for gas (network fees)

![Optimal reinvest time](https://i.imgur.com/LLQ0HXb.png)

### Step 3: Selection of Best Token Pair and Farm  
UNO automatically selects the most profitable token pairs and decentralized exchanges (DEX) for reinvestment, ensuring investor funds are consistently allocated to the highest-yielding opportunities.

### Step 4: Continuous Cycle  
The yield farming, liquidity mining, and reinvesting processes repeat continuously, maintaining investor liquidity in the most profitable pools at all times.

### Step 5: Flexible Withdrawals  
Investors can request to withdraw all or a portion of their liquidity at any time. Withdrawals are always made in the original tokens initially deposited, regardless of whether LP tokens were staked.

---

[Learn more about UNO.farm](https://uno.farm)
