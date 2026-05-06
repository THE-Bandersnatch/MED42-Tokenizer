# Contracts Description

## MED42Token
- An ERC-20 token with 18 decimals.
- Initial supply of 42,000 tokens minted to the deployer.
- Standard ERC-20 functionality implemented using OpenZeppelin.

## MED42MultiSigToken
- Extends ERC-20 to include multi-signature transaction approval.
- Requires 2 confirmations for transaction execution.
- Allows owner to add or remove signers.
