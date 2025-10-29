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
    font-size: 0.7em;
    margin: 0.6rem 0;
  }
  p {
    margin: 0.5rem 0;
  }
---

# Security: SVM vs EVM

---

## Reentrancy Attack: EVM Vulnerability

**The DAO Hack - $60M stolen in 2016**

```javascript
contract Bank {
    mapping(address => uint) public balances;
    
    function withdraw(uint amount) public {
        require(balances[msg.sender] >= amount);
        
        // 1. Check balance (OK: user has 1 ETH)
        // 2. External call BEFORE updating state 💥
        (bool success,) = msg.sender.call{value: amount}("");
        require(success);
        
        // 3. Update balance (but attacker re-entered multiple times!)
        balances[msg.sender] -= amount;
    }
}

// Attacker exploits reentrancy
contract Attacker {
    Bank bank;
    function attack() external { bank.withdraw(1 ether); }
    
    receive() external payable {
        if (address(bank).balance >= 1 ether) {
            bank.withdraw(1 ether);  // Re-enter! Balance not updated yet
        }
    }
}
```

**Attack flow:** Check → Call → **Re-enter** → Call → **Re-enter** → ... → Update (too late!)

---

## Reentrancy Protection: SVM (Solana)

**Account locking at runtime level - Order doesn't matter!**

```rust
pub fn withdraw(ctx: Context<Withdraw>, amount: u64) -> Result<()> {
    let user = &mut ctx.accounts.user;
    let vault = &mut ctx.accounts.vault;
    
    // Even if we CPI BEFORE updating state...
    let cpi_ctx = CpiContext::new(
        ctx.accounts.system_program.to_account_info(),
        system_program::Transfer {
            from: vault.to_account_info(),
            to: user.to_account_info(),
        },
    );
    system_program::transfer(cpi_ctx, amount)?;
    
    // ...and update AFTER, reentrancy is STILL IMPOSSIBLE!
    user.balance = user.balance.checked_sub(amount)
        .ok_or(ErrorCode::InsufficientFunds)?;
    
    // Why? Solana LOCKS these accounts at transaction start:
    // - user account: LOCKED
    // - vault account: LOCKED
    // If malicious program tries to call back → TRANSACTION FAILS
    // Accounts can't be accessed by multiple transactions simultaneously!
    
    Ok(())
}
```

**Key difference:** Solana locks accounts at the **runtime/transaction level**, not code level!

---

## Integer Overflow: EVM Problem

**Solidity < 0.8.0 had no overflow protection**

```javascript
contract UnsafeToken {
    mapping(address => uint256) balances;
    
    function transfer(address to, uint256 amount) public {
        // If balance = 100 and amount = 200:
        // 100 - 200 = underflow → massive number!
        balances[msg.sender] -= amount;  // 💥 OVERFLOW
        balances[to] += amount;
    }
}
```

**Solution in Solidity 0.8+:** Automatic checks (but adds gas cost)

```javascript
// Reverts on overflow, but costs more gas
balances[msg.sender] -= amount;  // Now safe but slower
```

---

## Safe Math: Rust (SVM)

**Zero-cost safety - catches overflows at compile time**

```rust
pub fn transfer(ctx: Context<Transfer>, amount: u64) -> Result<()> {
    let from = &mut ctx.accounts.from;
    let to = &mut ctx.accounts.to;
    
    // Checked arithmetic - panics on overflow in debug, explicit in release
    from.balance = from.balance
        .checked_sub(amount)
        .ok_or(ErrorCode::InsufficientFunds)?;
    
    to.balance = to.balance
        .checked_add(amount)
        .ok_or(ErrorCode::Overflow)?;
    
    Ok(())
}
```

**Benefits:** Compile-time safety + explicit error handling + no gas overhead! ✅

---

## Security Summary

**SVM (Solana/Rust) Advantages:**
- ✅ **Reentrancy protection** - Borrow checker prevents at compile time
- ✅ **Safe math** - Checked arithmetic with zero runtime cost
- ✅ **Memory safety** - No null pointers, buffer overflows eliminated
- ✅ **Type safety** - Strong typing prevents many runtime errors

**EVM (Ethereum) Challenges:**
- ⚠️ **Reentrancy** - Requires manual patterns (checks-effects-interactions)
- ⚠️ **Integer overflows** - Fixed in 0.8+, but adds gas costs
- ⚠️ **Runtime errors** - Many issues only caught during execution
- ⚠️ **Gas-based security** - Protection mechanisms increase costs

---

## Real-World Impact

**Major EVM Exploits:**
- 🔴 The DAO Hack (2016): $60M - Reentrancy
- 🔴 Parity Wallet (2017): $280M - Ownership bug
- 🔴 BEC Token (2018): Infinite tokens - Integer overflow

**Solana's Record:**
- 🟢 No major reentrancy exploits
- 🟢 Rust prevents entire classes of vulnerabilities
- 🟢 Security through language design, not runtime checks

