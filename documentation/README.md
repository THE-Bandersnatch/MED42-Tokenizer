### **Documentation**

# **MED42 Token with Multisignature Security**

## **Overview**
The **MED42 (MED42)** token is an ERC20-compliant token deployed on **BSC Testnet** (BEP-20 compatible environment). It includes a **multisignature system** to enhance security for sensitive transactions, requiring multiple authorized signers to approve before execution.

This project was developed as part of the 42 School's "Tokenizer" exercise, showcasing blockchain development skills using Solidity, Hardhat, and OpenZeppelin libraries.

---

## **Features**
1. **ERC20 Token Standard**:
   - Fully compliant with the ERC20 standard for compatibility with wallets and exchanges.
   - Initial supply of **42,000 tokens** minted to the deployer's address.

2. **Multisignature System**:
   - Transactions require at least **two signatures** from authorized signers before execution.
   - Owners can add or remove signers dynamically.

3. **Security**:
   - Built using OpenZeppelin's audited libraries for robust and secure smart contract implementation.
   - Includes checks to prevent unauthorized access and double-spending.

4. **Deployment**:
   - Deployed on BSC Testnet for public testnet validation.
   - Verified on BscScan Testnet for transparency and accessibility.

---

## **Technical Details**
- **Token Name**: MED42
- **Token Symbol**: MED42
- **Decimals**: 18
- **Initial Supply**: 42,000 tokens
- **Blockchain Network**: BSC Testnet
- **Contract Address**: `TO_BE_FILLED_AFTER_DEPLOYMENT`
- [View on BscScan Testnet](https://testnet.bscscan.com/)

---

## **Folder Structure**
```
├── code/
│   ├── contracts/
│   │   ├── MED42Token.sol
│   │   ├── MED42MultiSigToken.sol
│   ├── tests/
│   │   ├── MED42MultiSigToken.ts
│   ├── scripts/
│       ├── deploy.ts
├── deployment/
│   ├── hardhat.config.ts
├── documentation/
│   ├── README.md
```

---

## **How It Works**
### Token Contract (ERC20)
- The `MED42Token` contract mints an initial supply of 42,000 tokens to the deployer's address upon deployment.
- The token uses OpenZeppelin's ERC20 implementation for standard functionality like transfers, approvals, and balances.

### Multisignature Contract
- The `MED42MultiSigToken` contract allows only authorized signers to propose and confirm transactions.
- Transactions are executed only when at least two signers approve them.

---

## **Steps to Use**
1. Open the project folder and install dependencies from `code/`:
    ```bash
    cd code
    npm install
    ```

2. Compile the contracts:
    ```bash
    npx hardhat compile
    ```

3. Run tests to ensure functionality:
    ```bash
    npx hardhat test
    ```

4. Deploy the contract on BSC Testnet (see deployment README).

5. Interact with the deployed contract using Hardhat scripts or directly via BscScan.