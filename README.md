# nelo

**Crypto Banking for Nigeria — via WhatsApp**  
_Buy crypto, create virtual cards, send money — all in a chat._

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)  
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)  
![Base](https://img.shields.io/badge/Base-0052FF?style=flat&logo=base&logoColor=white)  
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white)  
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)

---

## 🏦 **What is Nelo?**

**Nelo** is a **fintech platform** that lets **Nigerians use stablecoins directly from **WhatsApp\*\* — no app download required.

Users can:

- Buy cNGN with NGN via bank transfer
- Get USDC from faucet
- Create **virtual cards** for online payments
- Send money to `.base.eth` names or wallet addresses
- Withdraw to local bank accounts

All powered by **Base blockchain**, secured with **Nelo Custody Contract**, and integrated with **Flutterwave**, **cNGN API**, and **Meta WhatsApp**.

---

## 📂 **Monorepo Structure**

```bash
nelo/
├── backend/                  # Node.js + Express + Prisma (WhatsApp Bot & API)
├── frontend/                 # Next.js 15 + Tailwind (Marketing Site)
├── contracts/                # Solidity + Hardhat (Nelo Custody Contract)
├── .env.example              # Shared environment template
├── package.json              # Root workspace config
└── README.md                 # This file
```
