# TrustLoop

**Decentralized Rotating Saving Platform**

TrustLoop is a decentralized Rotating Saving platform built on Base chain, bringing transparency, security, and efficiency to the traditional Indonesian social finance system (Arisan) through smart contracts.

## 🎯 Problem Statement

- **Trust & Fraud Risk**: Organizers or members can run away with funds
- **Lack of Transparency**: Manual drawing process can be rigged
- **Inefficiency**: Fund collection and record keeping done manually
- **Limited Access**: Difficult to create arisan groups with unknown people

## 🚀 Solution

TrustLoop uses smart contracts to create a secure, transparent, and automated arisan system:

### Smart Contract Security
- Funds stored in immutable smart contracts
- Automated winner selection with on-chain randomness
- Automatic fund distribution and escrow management
- Security deposits prevent defaults

### Dual Payment System
- **Monthly Contribution**
- **Security Deposit**

### 60/40 Payout System with Platform Fee
- **Winners receive**: 60% immediate payout 
- **Platform fee**: 2.5% 
- **Escrow held**: 40% for security 
- **Progressive Escrow**
- **Final Distribution**: All escrow distributed to non-defaulting members

## 🛡️ Security Features

### 1. Default Protection
- Security deposits automatically cover missed payments
- Defaulting members lose deposits and reputation
- Group continues with remaining members
- Pot automatically adjusts for remaining members

### 2. Reputation System
- On-chain reputation tracking (0-10 levels)
- Defaults reduce reputation score
- Higher reputation = higher contribution limits
- Prevents repeat offenders from joining new groups

### 3. One-Time Winner Rule
- Each member can only win once per group
- Ensures fair distribution
- Prevents gaming the system

## 💰 Staking Feature

In addition to the rotating savings system, TrustLoop introduces a **staking mechanism** that allows group funds (including escrow and idle balances) to earn passive yield through on-chain DeFi vaults.

### 🔹 How It Works
- Each group’s collective funds are automatically staked into a DeFi vault during the rotation period.
- Yields generated from staking are **distributed proportionally** among members based on participation and contribution duration.
- Funds remain **secure and transparent** under the group’s smart contract until unstaked.

### 🔹 Example Return Calculation (3% APY)
| Members | Return per Member |
|---------|-------------------|
|   2     |       0.25%       |
|   3	  |       0.38%       | 
|   4	  |       0.50%       |
|   5     |       0.63%       |
|   6     |       0.75%       |
|   7	  |       0.88%       |
|   8	  |       1.00%       |
|   9	  |       1.13%       |
|   10	  |       1.25%       |
|   11	  |       1.38%       |
|   12    |       1.5%        |
