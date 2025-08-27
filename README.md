
# 🏛 PulseMarkets Backend

This is the backend for a decentralized prediction marketplace, inspired by platforms like **Polymarket**.  
It handles user management, market creation, betting, transactions, and communication with deployed **Solidity smart contracts** on the blockchain.  

---

## 🚀 Tech Stack

- **Node.js** – runtime environment
- **Express.js** – web server and routing
- **Prisma ORM** – database access and schema management
- **PostgreSQL (or MySQL)** – relational database
- **Ethers.js** – blockchain interactions (contracts, transactions, event listeners)
- **Solidity** – smart contracts
- **Hardhat** – contract compilation, deployment, and testing

---

## 📂 Project Structure

.
├── config/ # Database & environment configuration
├── contracts/ # Solidity smart contracts (source code)
│ ├── Market.sol
│ └── MarketFactory.sol
├── prisma/ # Prisma schema and migrations
│ └── schema.prisma
├── src/
│ ├── routes/ # Express route definitions
│ │ ├── auth.routes.js
│ │ ├── bet.routes.js
│ │ ├── blockchain.routes.js
│ │ ├── market.routes.js
│ │ └── transaction.routes.js
│ ├── controllers/ # Business logic for routes
│ ├── services/ # Database + blockchain service layer
│ ├── middlewares/ # Auth, validation, error handling
│ └── contracts/ # Compiled contract artifacts (ABIs)
├── package.json
├── hardhat.config.js # Hardhat setup for Solidity
└── README.md