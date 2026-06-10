# 🌾 AgriChain Blockchain

**Blockchain Solutions for a Secure and Transparent Agricultural Supply Chain**

An agricultural product traceability platform using **Blockchain** technology combined with an **AI Assistant** to ensure transparency, security, and immutability of agricultural supply chain data.

---

## ✨ Key Features

### 🔗 Blockchain Dashboard

- **Real-time Statistics:** Total blocks, transactions, products, certifications
- **Block Explorer:** View details of each block, Merkle Root, Gas
- **Transaction Browser:** Search and filter by action/status/product
- **Validator List:** Stake, Uptime, Reputation, Blocks Validated

### 📦 Product Traceability

- **9 Supply Chain Stages:** Harvesting → Processing → Packaging → Shipping → Warehousing → Inspection → Certification → Delivery → Retail
- **Visual Timeline:** Display the entire product journey
- **Environmental Data:** Temperature and humidity at each stage
- **Digital Certifications:** GlobalG.A.P., VietGAP, Organic, HACCP, ISO 22000

### ⛓️ Smart Contracts (Real Blockchain)

- **ProductRegistry.sol** — Register products on the blockchain (immutable record)
- **SupplyChainTracker.sol** — Record & verify supply chain events
- **MetaMask Wallet** — Sign transactions, authenticate users
- **Hardhat Local Node** — Local blockchain dev environment
- **Testnet Deployment** — Polygon Amoy / Sepolia

### 🤖 Integrated AI Assistant

- **Product Analysis:** Look up detailed information for each product
- **Quality Assessment:** Analyze quality scores and suggest improvements
- **Transaction Monitoring:** Track recent transactions, detect anomalies
- **Environmental Alerts:** Detect temperature/humidity threshold violations
- **Security Analysis:** Explain how blockchain mechanisms protect data

---

## 🛠 Technology Stack

| Layer          | Technology                               |
| -------------- | ---------------------------------------- |
| **Frontend**   | Next.js 16, React 19, TypeScript 5       |
| **Styling**    | Tailwind CSS v4, Radix UI, shadcn        |
| **Blockchain** | Solidity, Hardhat, viem, wagmi, MetaMask |
| **Database**   | PostgreSQL (Neon) + Prisma ORM v7        |
| **AI Agent**   | Rule-based + NLP Analysis Engine         |
| **Icons**      | Lucide React                             |

---

## 🚀 Installation & Setup

### Prerequisites

- Node.js 20+
- pnpm
- PostgreSQL (or Neon Serverless)
- MetaMask browser extension

### Step 1: Install Dependencies

```bash
# Clone repository
git clone <repo-url>
cd blockchain-project

# Install all dependencies
pnpm install
```

### Step 2: Configure Environment

```bash
# Set up environment variables
cp .env.example .env
# Edit DATABASE_URL in .env (PostgreSQL connection string)
```

### Step 3: Initialize Database

```bash
# Create migration and generate Prisma Client
pnpm prisma migrate dev --name init
pnpm prisma generate

# Seed sample data into PostgreSQL
npx tsx prisma/seed.ts
```

### Step 4: Run Fullstack (3 Terminals)

Open **3 separate terminals**:

```bash
# ============ Terminal 1: Hardhat Local Blockchain ============
npx hardhat node
# → Hardhat node running at http://127.0.0.1:8545
# → Creates 20 test accounts with 10000 ETH each

# ============ Terminal 2: Deploy Smart Contracts ============
npx hardhat run scripts/deploy.ts --network localhost
# → Deploy ProductRegistry + SupplyChainTracker
# → Seed 2 sample products + 3 supply chain events
# → Prints contract addresses

# ============ Terminal 3: Next.js Dev Server ============
pnpm dev
# → Open http://localhost:3000
```

### Step 5: Connect MetaMask

1. Open **MetaMask** → Settings → Networks → **Add Network (Manual)**
2. Enter Hardhat Local details:
   - **Network Name:** `Hardhat Localhost`
   - **RPC URL:** `http://127.0.0.1:8545`
   - **Chain ID:** `31337`
   - **Currency Symbol:** `ETH`
3. **Import test account** from Terminal 1 (copy private key of Account #0)
4. Go to the **Contracts** tab on the Dashboard → Connect Wallet
5. **Register products** & **Record events** on the real blockchain!

---

## 🧪 Run Smart Contract Unit Tests

```bash
# Run all tests (9 tests)
npx hardhat test

# Run tests + gas report
REPORT_GAS=true npx hardhat test
```

---

## 🌐 Deploy to Testnet (Polygon Amoy / Sepolia)

```bash
# 1. Add PRIVATE_KEY to .env
# PRIVATE_KEY=your_wallet_private_key_here

# 2. Deploy to Polygon Amoy
npx hardhat run scripts/deploy.ts --network polygonAmoy

# 3. Deploy to Sepolia
npx hardhat run scripts/deploy.ts --network sepolia

# 4. Update contract addresses in src/lib/web3.ts
# (NEXT_PUBLIC_PRODUCT_REGISTRY_ADDRESS, NEXT_PUBLIC_SUPPLY_CHAIN_TRACKER_ADDRESS)
```

---

## 📊 Data Structure

```
validators          → Blockchain network validators
blocks              → Blockchain blocks (Merkle Tree)
transactions        → Supply chain transactions (with digital signatures)
products            → Agricultural products (8 categories)
supply_chain_events → Supply chain events
blockchain_stats    → Aggregated statistics
```

---

## 🔌 API Endpoints

| Endpoint                              | Description                |
| ------------------------------------- | -------------------------- |
| `GET /api/blockchain-stats`           | Blockchain statistics      |
| `GET /api/blocks?page=&limit=`        | List blocks                |
| `GET /api/blocks/:index`              | Block details              |
| `GET /api/transactions?filters`       | List transactions          |
| `GET /api/transactions/:id`           | Transaction details        |
| `GET /api/products?search=&category=` | List products              |
| `GET /api/products/:id`               | Product details + timeline |
| `GET /api/validators`                 | List validators            |
| `POST /api/ai-agent`                  | AI Assistant data analysis |

---

## ⛓️ Smart Contracts

### ProductRegistry.sol

```solidity
// Register agricultural product (immutable record)
registerProduct(productId, name, category, origin, farmName, farmerId, harvestDate)
getProduct(productId) → Product
productExists(productId) → bool
getProductCount() → uint256
getFarmerProducts(address) → string[]
```

### SupplyChainTracker.sol

```solidity
// Record supply chain events (9 stages)
recordEvent(productId, action, location, responsibleParty, temperature, humidity, notes) → bytes32
verifyEvent(productId, stepIndex)                 // Only Verifier can verify
getProductEvents(productId) → SupplyChainEvent[]
getSupplyChainEvent(productId, stepIndex) → SupplyChainEvent
```

### Dashboard Tabs

| Tab              | Description                               |
| ---------------- | ----------------------------------------- |
| Overview         | Blockchain stats + latest blocks          |
| Blocks           | Block Explorer                            |
| Transactions     | Transaction Browser + Filter              |
| Products         | Product Traceability Timeline             |
| Validators       | Stake, Uptime, Reputation                 |
| **Contracts** 🆕 | **MetaMask + Register + Record + Verify** |
| **AI Agent** 🤖  | Supply chain analysis chat                |

---

## 🤖 AI Agent

The AI Agent uses a **rule-based** analysis engine combined with real blockchain data to:

- Analyze product journeys
- Perform anomaly detection
- Assess environmental conditions
- Suggest quality improvements
- Explain blockchain security mechanisms

---

## 📝 License

MIT
