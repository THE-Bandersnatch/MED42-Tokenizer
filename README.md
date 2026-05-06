# MED42 Token

## Project Choices
- Blockchain Platform: BNB Smart Chain (BSC Testnet)
- Development Framework: Hardhat
- Token Standard: ERC20 (BEP-20 compatible on BSC)

## Technical Decisions
- Used OpenZeppelin for standard, secure token implementation
- Chose BSC Testnet for deployment and public verification
- Implemented initial supply of 42,000 tokens

## Contract Details
- **Token Name**: MED42
- **Token Symbol**: MED42
- **Network**: BSC Testnet
- **Contract Address**: `TO_BE_FILLED_AFTER_DEPLOYMENT`
- **Blockchain Explorer Link**: `TO_BE_FILLED_AFTER_VERIFICATION`

## Deployment Details
- **Deployer Address**: `TO_BE_FILLED_AFTER_DEPLOYMENT`
- **Deployment Network**: BSC Testnet
- **Total Supply**: 42,000 tokens
- **Deployment Demo**: `OPTIONAL_LINK`

## Quick Deployment (BSC Testnet)
1. Create a `.env` file in `code/`:
   - `PRIVATE_KEY=your_wallet_private_key_without_0x`
   - `BSC_TESTNET_RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545`
   - `BSCSCAN_API_KEY=your_bscscan_api_key`
2. Ensure your deployer wallet has test BNB (faucet).
3. From `code/`, install dependencies and compile:
   - `npm install`
   - `npx hardhat compile --config ../deployment/hardhat.config.ts`
4. Deploy:
   - `npx hardhat run scripts/deploy.ts --network bscTestnet --config ../deployment/hardhat.config.ts`
5. Verify on BscScan:
   - `npx hardhat verify --network bscTestnet --config ../deployment/hardhat.config.ts <DEPLOYED_CONTRACT_ADDRESS> <OWNER_ADDRESS>`