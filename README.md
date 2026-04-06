# Decentralized Freelancing Platform (MVP)

## What this is
An MVP decentralized freelancing marketplace on Ethereum Sepolia with a smart-contract escrow:
- Client creates a job for a specific freelancer
- Freelancer accepts
- Client funds escrow
- Freelancer submits milestone
- Client releases funds (or cancels for refund)

## Prereqs
- Node.js + npm
- MetaMask with Sepolia ETH
- A Sepolia RPC URL (Infura/Alchemy/etc.)

## Setup
1. Copy env file:
   - Create `.env` from `.env.example` and fill `RPC_URL` + `PRIVATE_KEY`
2. Install deps:
   - `npm install`

## Compile + test
- `npm run compile`
- `npm test`

## Deploy to Sepolia
- `npm run deploy:sepolia`

Deployment output is saved to:
- `deployments/sepolia/DecentralizedFreelancingEscrow.json`

This JSON includes `address` and `abi` for the backend/frontend to interact with the contract.

## Run backend + frontend
1) Backend:
- `cd backend`
- Create `backend/.env` from `backend/.env.example` and set `RPC_URL`
- `npm run dev`

2) Frontend:
- `cd frontend`
- Create `frontend/.env.local` from `frontend/.env.example`
- Set `NEXT_PUBLIC_CONTRACT_ADDRESS` to the deployed address (printed on deploy)
- `npm run dev`

