# Vesting on UNO

Certain farming pools apply parameters regarding how reward tokens are distributed to investors. A common approach is using a vesting period for reward tokens.

## What is Vesting?

Vesting manages the excess token supply created by increases in Total Value Locked (TVL) and accelerated farming speeds. The goal of vesting is to reduce market pressure on token prices and encourage long-term investments by gradually releasing earned rewards over a specified period.

## UNO Protocol and Vesting

The UNO.farm protocol accounts for the vesting mechanisms employed by certain farming pools, such as the Everscale FlatQube reinvestment system.

### Key Vesting Terms:

- **Vesting ratio**: Percentage of reward tokens that are subject to vesting.
- **Vesting period**: Duration for which tokens remain locked (vested).
- **Vesting end date**: Date when all vested rewards are fully unlocked.
- **Entitled reward**: Tokens that have been earned and are vested but not yet claimable.
- **Unclaimed reward**: Tokens gradually unlocked and ready for claiming.

Pools can set their own parameters for vesting ratios and periods.

### Example:

- Vesting ratio: **100%**
- Vesting period: **120 days**

This means when reward tokens are paid out, they are immediately locked (vested) as entitled rewards and become claimable gradually over the 120-day period.

In the FlatQube system specifically, rewards are distributed every second. Consequently, the vesting end date continuously shifts:

- The first reward deposited into vesting can be claimed exactly after 120 days.
- Each subsequent reward pushes the end date forward by one second.

Practically, **1/120th of the entitled reward** moves to the unclaimed rewards daily, as **1/(60×60×24×120)** of entitled rewards are unlocked each second. If investors keep liquidity in the pool, rewards continue to accrue, remain vested, and are gradually released, meaning the final vesting end date remains dynamic.

If an investor decides to withdraw liquidity from the pool, no further rewards accrue, allowing the vesting end date to be fixed exactly 120 days from withdrawal.

---

[Learn more about UNO.farm](https://uno.farm)
