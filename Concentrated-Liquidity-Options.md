# Concentrated Liquidity Options

UNO.farm provides yield farming options similar to the Uniswap V3 concentrated liquidity model, enabling liquidity providers (LPs) to allocate their assets within custom price ranges rather than across the entire price curve.

## Standard vs. Concentrated Liquidity

In traditional liquidity models, liquidity is distributed evenly along the entire price curve, following the formula:

x * y = k


Here, LP assets cover all price ranges from zero to infinity, often resulting in inefficient allocation and under-utilized liquidity.

### Concentrated Liquidity Model

With concentrated liquidity, LPs define specific price ranges where their assets will provide liquidity, aligning with their personal risk and return preferences.

**Example:**

- Pool tokens: ETH and DAI  
- Initial price: 1 ETH = 1,500 DAI  
- Investment: 1 ETH ($1,500) + 1,500 DAI ($1,500)  
- Total pool: 10 ETH and 15,000 DAI  
- Your share: 10% of pool profits

**Standard model:**  
You earn rewards regardless of how token prices fluctuate. However, if price changes are minimal, liquidity is tied up inefficiently across unused price ranges.

**Concentrated liquidity model:**  
You specify the ETH/DAI price range (e.g., between $1,000 and $2,000). Your liquidity is concentrated in this range, typically generating higher returns. If prices remain within your specified range, you earn rewards. If prices move outside this range, you earn nothing, making this approach higher-risk but potentially more rewarding.

---

[Learn more about UNO.farm](https://uno.farm)
