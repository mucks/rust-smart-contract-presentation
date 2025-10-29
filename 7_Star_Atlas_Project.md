---
marp: true
theme: default
paginate: true
class: invert
style: |
  section {
    background-color: #1a1a1a;
    color: #ffffff;
    padding: 50px;
  }
  h1, h2, h3 {
    color: #ffffff;
  }
  img {
    border-radius: 10px;
  }
---

# Star Atlas
## AAA Gaming Meets Blockchain

![bg right:45%](https://pbs.twimg.com/media/E4fVqVMVgAEjGVj?format=jpg&name=large)

**Grand Strategy Space Exploration MMO**

Built entirely on Solana blockchain

---

## What is Star Atlas?

![width:1000px](https://staratlas.com/assets/Press-Kit/Screenshot-Atlas-View.png)

- **AAA-quality** space exploration metaverse
- **Player-owned economy** - All assets are NFTs
- **Real-time strategy** combat and resource management
- **Massive multiplayer** - Thousands of concurrent players
- **Play-to-earn** mechanics with $ATLAS and $POLIS tokens

---

## Why Solana? Performance Requirements

**Star Atlas requires:**

- 🎮 **Real-time gameplay** - Sub-second transaction finality
- 💰 **Micro-transactions** - Hundreds per player per session
- 🚀 **NFT trading** - Ships, resources, land parcels
- 🏪 **In-game marketplace** - Continuous buy/sell orders
- ⚔️ **Combat events** - Multiple assets changing hands instantly

**Transaction volume:** 10,000+ players × 50 transactions/hour = **500,000+ TPS needed**

Only Solana can handle this! ⚡

---

## Star Atlas on Solana vs Ethereum

<style scoped>
table {
  width: 100%;
  margin-top: 1rem;
  font-size: 0.85em;
}
th {
  background-color: #2a2a2a;
  padding: 0.6rem;
  font-size: 1.1em;
}
td {
  padding: 0.6rem;
  vertical-align: top;
}
</style>

| **Requirement** | **Solana** | **Ethereum** |
|---|---|---|
| **Transaction Speed** | 400ms finality ✅ | 12+ seconds ❌ |
| **Cost per Action** | $0.00025 ✅ | $5-50+ ❌ |
| **Daily Game Costs (1 player)** | ~$0.01 ✅ | ~$250-2,500 ❌ |
| **NFT Minting** | Instant, cheap ✅ | Slow, expensive ❌ |
| **Real-time Experience** | Seamless ✅ | Impossible ❌ |

**Result:** Star Atlas is only feasible on Solana!

---

## How Star Atlas Uses Solana

![bg right:40%](https://miro.medium.com/v2/resize:fit:1400/1*8kEWqGpXqKYRqZqvqP6hHw.jpeg)

**On-chain Game Mechanics:**

### 1. NFT Ships & Assets
- Each ship is an NFT with attributes
- Upgradeable and tradeable

### 2. Resource Mining
- Players mine resources on-chain
- Continuous micro-transactions

### 3. Marketplace
- Decentralized exchange for all assets
- Real-time order matching

### 4. Staking & Governance
- $POLIS for DAO governance
- Stake ships for rewards

---

## Transaction Statistics

![width:900px](https://staratlas.com/assets/Press-Kit/Screenshot-Faction-Fleet.png)

**Star Atlas by the numbers:**

- 📊 **50M+ transactions** processed since launch
- 🎮 **100K+ unique wallets** interacting with game
- 🚀 **380K+ NFT ships** minted and traded
- 💎 **$150M+ trading volume** on marketplace
- ⚡ **~5,000 TPS** during peak gameplay events

**Cost on Ethereum:** Would be **$125M+** in gas fees alone! 💸

---

## Technical Architecture

```rust
// Example: Star Atlas Ship NFT Structure (simplified)
#[account]
pub struct Starship {
    pub owner: Pubkey,
    pub ship_class: ShipClass,
    pub health: u32,
    pub fuel: u32,
    pub cargo_capacity: u32,
    pub weapons: Vec<Weapon>,
    pub location: Coordinates,
    pub staked: bool,
}

// Fast, on-chain updates during gameplay
pub fn mine_resource(ctx: Context<Mine>) -> Result<()> {
    let ship = &mut ctx.accounts.ship;
    let resource = &mut ctx.accounts.resource;
    
    ship.fuel -= 1;  // Consume fuel
    resource.amount += 10;  // Collect resources
    
    // Instant confirmation - player sees update immediately!
    Ok(())
}
```

---

## Why Ethereum Can't Support Star Atlas

**Fundamental Limitations:**

### 1. Cost Barrier 💰
- Mining resources 50x/day = $250-500 per player per day
- Game would be economically unplayable

### 2. Speed 🐌
- 12-second finality breaks real-time gameplay
- Combat would be turn-based with long waits

### 3. Scalability 📈
- Network congestion during popular games
- CryptoKitties crashed Ethereum with far less complexity

### 4. User Experience 😤
- Every action needs wallet confirmation + gas
- Players would rage quit

**Solana makes AAA gaming possible!** 🎮

---

## Future Vision

![bg left:35%](https://staratlas.com/assets/Press-Kit/Opal-Jet-Hangar.png)

**Roadmap:**
- ✨ Unreal Engine 5 graphics
- 🌍 Massive persistent universe
- 🤖 AI-driven NPCs on-chain
- 🏛️ Full DAO governance
- 📱 Mobile companion apps

**Only possible with Solana:**
- High throughput (65K+ TPS)
- Low latency (400ms finality)
- Minimal costs ($0.00025/tx)
- Developer-friendly Rust tooling

---

## Key Takeaway

**Star Atlas demonstrates:**

✅ **AAA gaming on blockchain is real** - Not just simple games
✅ **Solana enables new possibilities** - Impossible on other chains
✅ **Real-time, complex experiences** - With player ownership
✅ **Sustainable economics** - Players actually profit
✅ **Mainstream adoption potential** - Gamers can afford to play

**The future of gaming is on Solana!** 🚀

