## Manual End-to-End Checklist (Sepolia)

### Prereqs
1. Two MetaMask accounts with Sepolia ETH:
   - Account A = client
   - Account B = freelancer
2. A Sepolia RPC URL in `.env` / `backend/.env`.

### Deploy contract
1. In project root, create `.env` from `.env.example` and set `RPC_URL` + `PRIVATE_KEY`.
2. Deploy:
   - `npm run deploy:sepolia`
3. Note the printed contract address and confirm:
   - `deployments/sepolia/DecentralizedFreelancingEscrow.json` exists

### Start backend
1. In `backend/`, create `backend/.env` from `backend/.env.example` and set `RPC_URL`.
2. Run:
   - `npm run dev`
3. Verify:
   - `GET http://localhost:4000/health` returns `{ ok: true }`

### Start frontend
1. In `frontend/`, create `frontend/.env.local` from `frontend/.env.example`.
2. Set:
   - `NEXT_PUBLIC_CONTRACT_ADDRESS=<deployed_address>`
3. Run:
   - `npm run dev`
4. Open:
   - `http://localhost:3000`

### Escrow happy path
1. Connect MetaMask (Account A).
2. Create job:
   - Set `Freelancer address` to Account B
   - Set `Budget (ETH)` and `metadataURI`
   - Click `createJob`
3. Switch MetaMask to Account B.
4. Accept job:
   - jobId `0` (first job)
   - Click `acceptJob`
5. Switch MetaMask to Account A.
6. Fund job:
   - Ensure `Budget (ETH)` matches what you used in create step
   - Click `fundJob`
7. Switch MetaMask to Account B.
8. Submit milestone:
   - Set `milestoneURI`
   - Click `submitMilestone`
9. Switch MetaMask to Account A.
10. Release:
   - Click `release`
11. Verify:
   - Account B balance increases (approx) by the funded amount
   - Backend dashboard shows the created job when role/address matches

### Cancel/refund path
1. Repeat create/accept/fund steps for a new jobId (1, 2, ...).
2. Client clicks `cancel`.
3. Verify:
   - Client balance is refunded (minus gas)
   - Further `release` calls fail for that jobId

