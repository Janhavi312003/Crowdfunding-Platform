# 🌱 Crowdfunding Platform — Web3 dApp

A decentralized crowdfunding app: anyone can start a campaign, and supporters donate ETH that goes **straight to the campaign owner's wallet** through a smart contract. There's no middleman and no platform fee, and every donation is public on-chain.

![Solidity](https://img.shields.io/badge/Solidity-0.8.9-363636?logo=solidity)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-38BDF8?logo=tailwindcss&logoColor=white)
![thirdweb](https://img.shields.io/badge/thirdweb-SDK-F213A4)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?logo=hardhat&logoColor=black)

## ✨ Features

- **Create campaigns** with a title, story, funding goal, deadline, and cover image
- **Donate in ETH** directly from MetaMask
- **Live progress**: amount raised, days left, and the full list of donors
- **Profile page** showing the campaigns you created
- **Search** campaigns by title
- **Responsive UI** with a sidebar dashboard

## 🏗️ How it works

```
React (Vite) UI ──► thirdweb React SDK ──► CrowdFunding.sol (EVM)
     │                                        │
     └── MetaMask signs transactions          └── stores campaigns, sends donations to owner
```

### Smart contract: `crowdfunding/contracts/CrowdFunding.sol`

| Function | What it does |
|---|---|
| `createCampaign(owner, title, description, target, deadline, image)` | Saves a new campaign and returns its id |
| `donateToCampaign(id)` | Payable. Records the donor and forwards the ETH to the campaign owner |
| `getDonators(id)` | Returns donor addresses and amounts |
| `getCampaigns()` | Returns all campaigns for the UI |

## 🧰 Tech stack

| Layer | Tools |
|---|---|
| Smart contract | Solidity, Hardhat, thirdweb deploy |
| Frontend | React, Vite, Tailwind CSS, React Router |
| Web3 | thirdweb React SDK, ethers, MetaMask |

## 🚀 Run locally

```bash
# 1. Contract
cd crowdfunding
npm install
npx thirdweb@latest deploy        # deploy and copy the contract address

# 2. Frontend
cd ../client
npm install
# paste your contract address into src/context/index.jsx
npm run dev
```

## 📚 What I learned

- Modelling on-chain data with `struct` and `mapping`, and returning arrays of structs to the UI
- Payable functions and sending ETH safely with `call`
- Connecting a React app to a contract: reading data, sending transactions, handling wallet state
- Turning wei and Unix timestamps into readable amounts and dates in the UI

## 👥 Contributors

- [Janhavi Sonurkar](https://github.com/Janhavi312003)
- [Anish Singh](https://github.com/anishsingh90)
