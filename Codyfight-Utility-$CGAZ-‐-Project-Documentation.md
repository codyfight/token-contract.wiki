# Codyfight Utility $CGAZ - Project Documentation

Visit the official [Codyfight website](https://codyfight.com) for more information.

- Official [White Paper](https://codyfight.gitbook.io/white-paper)
- Repository: [Codyfight Token Contract](https://github.com/codyfight/token-contract/blob/main/contracts/CGAZ.sol)
- [SKALE chain - Testnet](https://lanky-ill-funny-testnet.explorer.testnet.skalenodes.com/token/0x8756f45Dd9595c69e98f71FE7AF7c0A0CA3FE00A)

# Functional Requirements

## Project Purpose

**CGAZ** is a utility token integral to the Codyfight gameplay, operating on the [SKALE](https://skale.space/) blockchain. Unlike CTOK, CGAZ has no monetary value and cannot be traded, but it is essential for in-game utilities such as repairs, renaming, and other gameplay functionalities.

CGAZ supports the Codyfight ecosystem by enabling players to maintain and enhance their in-game assets and abilities, thus facilitating sustained gameplay and continued earning of CTOK.

## Project Features

**CGAZ** is an [ERC-20](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/) compatible token, specifically designed for non-tradable in-game utilities. The token is non-transferable and non-approvable, with minting and burning being the main functionalities.

_References:_

- _[SKALE Blockchain](https://skale.space/)_
- _[ERC-20 Standard](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/)_

## Project Business Logic

The **CGAZ** smart contract establishes a utility token compliant with ERC-20 standards but with restricted functionalities:

- **Non-Transferable and Non-Approavable**: The CGAZ token cannot be transferred or approved for spending, ensuring it remains non-tradable and purely for in-game use. Both `_transfer` and `_approve` functions are overridden to always revert, thereby disabling these functionalities.

- **Minting and Burning**: Only the contract owner can mint new CGAZ tokens for player accounts. Players can perform token burning, allowing them to spend CGAZ on in-game utilities.

- **Faucet**: Users can claim a limited amount of CGAZ, ensuring they always have the resources to repair and keep their Codyfighters active in the game!

- **Airdrop**: New users can earn CGAZ tokens through airdrops even before registering. Once they join the game, they can deposit these tokens to unlock in-game utilities.

## Use Cases

**CGAZ** enhances gameplay by enabling players to perform specific in-game functions:

- **Repairs**: Players use CGAZ tokens to repair their Codyfighters, ensuring they are always ready to battle.
- **Renaming**: Players can rename their CAgents using CGAZ.
- **Additional Utilities**: CGAZ may be used for other game-related functions, fostering player engagement and enhancing the in-game experience.

These utilities make CGAZ a valuable asset for Codyfight players, enabling them to invest in and maintain their in-game presence.

_References:_

- _[Codyfight Gameplay](https://codyfight.gitbook.io/white-paper/gameplay)_

## Roles and Authorizations

- **Owner Role**:

  - **Role Description**: The contract owner has exclusive control over minting CGAZ tokens.
  
  - **Permissions**:
    - Mint CGAZ tokens for player accounts.
    - Burn tokens from player accounts as required by gameplay.
    - Deposit tokens to specific player accounts for in-game functions without the need for user-initiated gas fees.

These permissions ensure centralized control over token distribution, aligning with CGAZ's role as a restricted utility token within the Codyfight ecosystem.

_References:_

- _[ERC-20 Implementation](https://docs.openzeppelin.com/contracts/4.x/erc20)_

# Technical Requirements

## Project Components

The **CGAZ** token contract is an ERC-20 compliant smart contract with specific modifications to restrict transfer and approval functionalities. Key components include:

- **Minting**: The contract owner can mint new CGAZ tokens to any player account using the `mint` and `batchMint` functions.
  
- **Burning**: Players can burn their CGAZ tokens by spending them on in-game utilities and features.

- **Deposit**: Enables the contract owner to transfer tokens from a user’s wallet to their in-game wallet for seamless utility access.

- **Non-Transferable and Non-Approavable**: The `_transfer` and `_approve` functions are overridden to prevent token trading and approvals, restricting CGAZ’s use solely to in-game functionalities.

_References:_

- _[OpenZeppelin ERC-20](https://docs.openzeppelin.com/contracts/4.x/erc20)_

## Technologies Used

The CGAZ project utilizes several technologies to implement and manage the utility token:

- [**SKALE Blockchain**](https://skale.network/): Scalable, secure blockchain for fast and gas-free transactions.
- [**Solidity**](https://soliditylang.org/): Programming language for writing the smart contract.
- **[Node.js](https://nodejs.org/en) and [TypeScript](https://www.typescriptlang.org/)**: Backend services and scripting.
- **[Mocha](https://mochajs.org/) and [Chai](https://www.chaijs.com/)**: Testing framework and assertions library.
- [**Ethers.js**](https://docs.ethers.org/v6/): Ethereum interaction library.
- [**Hardhat**](https://hardhat.org/): Ethereum development environment.
- [**ERC-20 Standard**](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/): Ensures compatibility and interoperability with other blockchain tools.
- [**OpenZeppelin**](https://www.openzeppelin.com/): A library for secure smart contract development.
- [**NatSpec Docs**](https://docs.soliditylang.org/en/latest/natspec-format.html): Human-readable contract documentation (Ethereum Natural Language Specification Format)



