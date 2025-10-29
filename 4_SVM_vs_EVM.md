---
marp: true
theme: default
paginate: true
class: invert
style: |
  section {
    background-color: #1a1a1a;
    color: #ffffff;
  }
  h1, h2 {
    color: #ffffff;
  }
---

# SVM vs EVM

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
  color: #ffffff;
}
td {
  padding: 0.6rem;
  vertical-align: top;
}
tr:nth-child(even) {
  background-color: #252525;
}
</style>

| **Comparison** | **SVM (Solana)** | **EVM (Ethereum)** |
|---|---|---|
| **Architecture** | Parallel execution | Sequential execution |
| **Account Model** | Ownership-based accounts | State machine accounts |
| **Execution** | Multi-threaded, parallel processing | Single-threaded processing |
| **State Management** | Explicit account declarations | Implicit global state access |
| **Programming** | Low-level, manual account handling | High-level, automatic state |

