# StellarSave

## USDC Micro-Savings & Dollar Protection App Built on Stellar

---

# Overview

StellarSave is a micro-savings and dollar-protection application built on the Stellar Network. It enables users in high-inflation economies to save securely in USDC, protect their earnings from currency devaluation, and build financial stability through automated savings tools.

The platform leverages Stellar’s fast, low-cost blockchain infrastructure to provide instant, transparent, and borderless access to digital dollar savings.

StellarSave is designed for financial inclusion, empowering individuals without access to traditional dollar banking systems.

---

# Problem Statement

In many emerging markets (e.g., Nigeria and other high-inflation economies):

a. Local currencies rapidly lose value.  
b. Access to USD bank accounts is restricted or expensive.  
c. Savings options are limited and unreliable.  
d. Many individuals lack structured saving mechanisms.  
e. Small daily earnings are difficult to accumulate efficiently.

As a result, millions are unable to protect their income or build long-term financial security.

---

# Solution

StellarSave provides:

## 1. USDC-Based Savings

Users can:
a. Deposit funds and convert to USDC on Stellar.  
b. Hold savings in a stable, dollar-backed digital asset.  
c. Protect value from inflation and currency volatility.

## 2. Automated Micro-Savings (Round-Up System)

- Automatically round up transactions.
- Convert spare change into USDC savings.
- Encourage disciplined saving habits.

Example:  
If a user spends $4.60 → $0.40 is automatically saved in USDC.

## 3. Time-Locked Vaults

Users can:
a. Lock savings for predefined periods (e.g., 30, 90, 180 days).  
b. Prevent impulsive withdrawals.  
c. Earn reward incentives for completing lock periods.

## 4. Yield Strategies (Future Phase)

a. Integrate low-risk DeFi yield mechanisms.  
b. Provide transparent, on-chain yield distribution.  
c. Display real-time vault performance.

---

# Why Stellar?

1. 2–5 second transaction finality
2. Extremely low transaction fees
3. Built for cross-border payments
4. Native support for USDC
5. Secure and decentralized infrastructure

StellarSave utilizes:
a. USDC on Stellar for stable savings  
b. XLM for transaction fees  
c. Soroban smart contracts for vault automation (Phase 2)

---

# Frontend Architecture

This folder contains the user-facing application.

## Tech Stack

- Next.js
- React
- TypeScript
- Tailwind CSS
- Stellar SDK
- Freighter Wallet Integration

## Responsibilities

- Wallet connection
- USDC balance display
- Create savings vault UI
- Deposit & withdrawal interface
- Round-up savings configuration
- Transaction history dashboard
- Vault maturity tracking

## Security Model

- Non-custodial wallet integration
- All transactions signed client-side
- No private key storage
- Direct interaction with Stellar network

---

# Setup

```bash
npm install
npm run dev
```
