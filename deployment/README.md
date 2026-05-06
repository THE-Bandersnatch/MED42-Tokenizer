
# Deployment Guide (BSC Testnet)

This guide explains how to deploy and verify `MED42MultiSigToken` on BSC Testnet using your repository layout:
- `code/` for contracts, scripts and tests
- `deployment/` for `hardhat.config.ts`

## Prerequisites
1. Use a wallet dedicated to testing (MetaMask recommended).
2. Fund it with test BNB from the BSC testnet faucet.
3. Create a BscScan API key from [BscScan](https://bscscan.com/apis).

## Environment Variables
Create `code/.env`:

```env
PRIVATE_KEY=your_private_key_without_0x
BSC_TESTNET_RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545
BSCSCAN_API_KEY=your_bscscan_api_key
```

## Install Dependencies
Run from `code/`:

```bash
npm install
```

If this is a fresh setup, install required packages:

```bash
npm install @openzeppelin/contracts dotenv @nomicfoundation/hardhat-toolbox
npm install -D @typechain/hardhat @typechain/ethers-v6 typechain typescript ts-node
```

## Compile and Test
Run from `code/`:

```bash
npx hardhat compile --config ../deployment/hardhat.config.ts
npx hardhat test --config ../deployment/hardhat.config.ts
```

## Deploy to BSC Testnet
Run from `code/`:

```bash
npx hardhat run scripts/deploy.ts --network bscTestnet --config ../deployment/hardhat.config.ts
```

Expected output contains:
- deployer address
- contract address

Save both values for README and verification.

## Verify on BscScan
`MED42MultiSigToken` constructor takes one argument: `initialOwner`.

Run from `code/`:

```bash
npx hardhat verify --network bscTestnet --config ../deployment/hardhat.config.ts <CONTRACT_ADDRESS> <OWNER_ADDRESS>
```

After success, BscScan will show your verified source code.

## Common Issues
1. `insufficient funds`: add more test BNB.
2. `invalid api key`: regenerate and update `BSCSCAN_API_KEY`.
3. verification mismatch: confirm constructor args exactly match deployment.