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
  h2 {
    margin-bottom: 0.5rem;
  }
  pre {
    background-color: #2a2a2a;
    font-size: 0.75em;
    margin: 0.8rem 0;
  }
  p {
    margin: 0.5rem 0;
  }
---

# SVM vs EVM: Code Comparison

---

## Account Model: SVM (Solana)

**Explicit account declarations - Better security & parallelization**

```rust
pub fn transfer(ctx: Context<Transfer>, amount: u64) -> Result<()> {
    // All accounts explicitly declared
    let from = &mut ctx.accounts.from;
    let to = &mut ctx.accounts.to;
    
    from.balance -= amount;
    to.balance += amount;
    Ok(())
}

#[derive(Accounts)]
pub struct Transfer<'info> {
    #[account(mut)]
    pub from: Account<'info, UserAccount>,
    #[account(mut)]
    pub to: Account<'info, UserAccount>,
}
```

---

## Account Model: EVM (Ethereum)

**Implicit global state - Sequential execution required**

```javascript
contract Token {
    mapping(address => uint256) balances;
    
    function transfer(address to, uint256 amount) public {
        // Implicit state access - Cannot determine conflicts until runtime
        balances[msg.sender] -= amount;
        balances[to] += amount;
    }
}
```

**Problem:** EVM can't determine which accounts are touched before execution, preventing parallel processing.

---

## Parallel Execution: SVM Advantage

```rust
// Transaction 1: Alice → Bob
transfer(alice, bob, 100)

// Transaction 2: Charlie → David  
transfer(charlie, david, 50)
```

**SVM:** Executes both **in parallel** because it knows all accounts upfront:
- Tx1 touches: `alice`, `bob`  |  Tx2 touches: `charlie`, `david`
- No conflicts → **parallel execution** ⚡

**EVM:** Must execute **sequentially** due to implicit state access 🐌

---

## Benefits of SVM

**Advantages:**
- ✅ **65,000+ TPS** through parallel execution
- ✅ **Deterministic** - accounts declared upfront
- ✅ **Efficient** - no global state scanning  
- ✅ **Safer** - explicit dependencies reduce bugs

**EVM Limitations:**
- ❌ 15-30 TPS (sequential execution)
- ❌ Runtime state discovery
- ❌ Global state overhead

