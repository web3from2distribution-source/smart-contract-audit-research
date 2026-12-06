# FictionalVault — reentrancy in withdraw() [ILLUSTRATIVE EXAMPLE — fictional contract, not a real audit]

- **Date:** 2026-12-06
- **Scope:** FictionalVault (fictional, written for this example only)
- **Severity:** High
- **Status:** Illustrative example — not a real disclosure
- **Finding ID:** AR-EXAMPLE-001

## Summary

`FictionalVault.withdraw()` sends funds before updating the caller's balance. A caller contract can re-enter `withdraw()` inside the fund transfer and withdraw the same balance repeatedly, draining funds that belong to other depositors.

## Root cause

The function performs the external call before the state update, violating checks-effects-interactions. The balance is reduced only after the call returns, so during the call the balance still shows the full amount.

```solidity
function withdraw(uint256 amount) external {
    require(balances[msg.sender] >= amount, "insufficient");
    (bool ok, ) = msg.sender.call{value: amount}("");
    require(ok, "transfer failed");
    balances[msg.sender] -= amount; // too late: the call above can re-enter
}
```

## Impact

An attacker who has deposited once can withdraw more than their deposit, draining funds that belong to other depositors, up to the vault's full balance, in a single transaction.

## Reproduction

1. Deploy FictionalVault.
2. Deposit from an attacker contract.
3. Call `withdraw()` from the attacker contract; its fallback re-enters `withdraw()` while the balance is still un-updated.
4. Observe the amount drawn exceeds the deposit.

## Remediation

Update the balance before the external call (checks-effects-interactions), and add a reentrancy guard.

```solidity
function withdraw(uint256 amount) external nonReentrant {
    require(balances[msg.sender] >= amount, "insufficient");
    balances[msg.sender] -= amount; // effects before interaction
    (bool ok, ) = msg.sender.call{value: amount}("");
    require(ok, "transfer failed");
}
```

## References

- Checks-effects-interactions pattern (Solidity docs)

## Disclosure

Fictional example for the template only. Not a real finding, not a real project.
